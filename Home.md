Welcome to the xmake-repo wiki!
xmake has been working hard to solve the problem of C/C++ package dependency management and use. In order to facilitate C/C++ developers to quickly integrate and use C/C++ dependency packages, we are in [xmake-repo](https://github.com/xmake- io/xmake-repo) The package warehouse has maintained nearly 300 commonly used packages

Although it is far less than the packages provided by vcpkg and conan, we provide more powerful feature support: *version semantic support*, *cross-compilation package support*, *more platform support*, *customized package configuration and compilation Installation*, *Compile tool chain package remote pull support* etc.

In order to enrich our package warehouse and provide more high-quality C/C++ libraries for users to quickly integrate and use, we are now soliciting C/C++ libraries from open source authors.

If you are an open source author of the C/C++ library, as long as your library meets the following conditions:

1. github star >=300
2. Long-term active maintenance
3. There is a complete README introduction
4. There is at least one build tool maintenance: autotools, cmake, xmake, scons, meson, gnumake...

Then, you can tell me by replying to the message, I will continue to include it in our package warehouse, so that users can quickly use your library.

Reply method:

-Library description: xxx
-Warehouse address: xxx
-Main contributor: xxx

However, due to my limited time and energy, the specific collection time will be somewhat lagging. If it is not included in time, please wait patiently

Of course, if you have time, you can also refer to the document and submit it to our warehouse yourself. The process is also very simple: [Submit package to xmake warehouse instructions](https://xmake.io/#/zh-cn/package/remote_package ?id=Submit the package to the official warehouse)

In fact, it is similar to the maintenance method of homebrew. The definition of a package is probably as follows

```lua
package("libogg")

    set_homepage("https://www.xiph.org/ogg/")
    set_description("Ogg Bitstream Library")

    set_urls("https://gitlab.xiph.org/xiph/ogg/-/archive/$(version)/ogg-$(version).tar.gz",
             "https://gitlab.xiph.org/xiph/ogg.git")
    add_versions("v1.3.4", "62cc64b9fd3cf57bde3a9033e94534ba34313d2bb9698029f623121a4e47bb9b")
    add_patches("v1.3.4", path.join(os.scriptdir(), "patches", "1.3.4", "macos_fix.patch"), "e12c41ad71206777f399c1048914e5e5a2fe44e18d0d50ebe9bedbfbe0624c35")

    add_deps("cmake")
    if is_plat("cross") and is_subhost("windows") then
        add_deps("make")
    end

    on_install("windows", "macosx", "linux", "mingw", "iphoneos", "android", "cross", function (package)
        local configs = {"-DBUILD_TESTING=OFF"}
        table.insert(configs, "-DCMAKE_BUILD_TYPE=" .. (package:debug() and "Debug" or "Release"))
        table.insert(configs, "-DBUILD_SHARED_LIBS=" .. (package:config("shared") and "ON" or "OFF"))
        table.insert(configs, "-DCMAKE_POSITION_INDEPENDENT_CODE=ON")
        import("package.tools.cmake").install(package, configs)
    end)

    on_test(function (package)
        assert(package:has_cfuncs("ogg_sync_init", {includes = {"stdint.h", "ogg/ogg.h"}}))
    end)
```

If you are not an open source library author, but you have a C/C++ library you want to use, you can also reply to [issues#10](https://github.com/xmake-io/xmake-repo/issues/10), follow up Time, I will also consider inclusion.

### xmake introduction

[xmake](https://github.com/xmake-io/xmake) is a modern C/C++ build tool that provides convenient and quick C/C++ dependency package management and integration support

xmake not only can quickly integrate and use packages in package managers such as vcpkg, conan, brew, pacman, clib, dub, etc., but also has its own package manager and its own package warehouse maintenance [xmake-repo](https://github .com/xmake-io/xmake-repo)

The integrated use method is very simple, and supports multi-version semantic support, for example:

```lua
add_requires("tbox >1.6.1", "libuv master", "vcpkg::ffmpeg", "brew::pcre2/libpcre2-8")
add_requires("conan::openssl/1.1.1g", {alias = "openssl", optional = true, debug = true})
target("test")
    set_kind("binary")
    add_files("src/*.c")
    add_packages("tbox", "libuv", "vcpkg::ffmpeg", "brew::pcre2/libpcre2-8", "openssl")
```

At the same time, we also provide an independent cli package management tool xrepo to facilitate the management and maintenance of c/c++ packages, for example:

```console
$ xrepo install "zlib 1.2.x"
$ xrepo install zlib "tbox >=1.6"
$ xrepo install -p iphoneos -a arm64 zlib
$ xrepo install -p android [--ndk=/xxx] zlib
$ xrepo install -p mingw [--mingw=/xxx] zlib
$ xrepo install -p cross --sdk=/xxx/arm-linux-musleabi-cross zlib
```

![](https://xrepo.xmake.io/assets/img/xrepo.gif)

### Related Links

-[xmake](https://github.com/xmake-io/xmake)
-[xmake-repo](https://github.com/xmake-io/xmake-repo)
-[xrepo](https://github.com/xmake-io/xrepo)