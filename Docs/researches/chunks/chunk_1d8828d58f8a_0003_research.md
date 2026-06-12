# Chunk Research: chunk_1d8828d58f8a_0003

Source path: `sources/gcc/libstdc++-v3/configure`  
Line range: 17206-27120

## Scope

This chunk is a generated Autoconf shell-script segment for libstdc++ configuration. It starts at the end of the NLS/gettext search and then performs most of the libstdc++ feature probing for allocator/header models, wchar/C99/C11/TR1 support, OS and libc facilities, native linker flags, math function declarations, TLS, random-device support, and the beginning of iconv dependency discovery. The chunk ends mid-loop inside the iconv library resolution logic.

## APIs And Options

- `--enable-libstdcxx-allocator`: accepts `new`, `malloc`, `yes`, `no`, or `auto`; `yes`/`no` are normalized to `auto`, and `auto` resolves to `new` for all visible target cases. Sets `ALLOCATOR_H` and `ALLOCATOR_NAME`.
- `--enable-cheaders` and `--enable-cheaders-obsolete`: selects `c`, `c_global`, or obsolete `c_std`; `c_std` errors unless explicitly allowed. Sets `C_INCLUDE_DIR` and may force `c_compatibility=yes`.
- `--enable-long-long`, `--enable-wchar_t`, `--enable-c99`, `--enable-concept-checks`, `--enable-libstdcxx-debug-flags`, `--enable-libstdcxx-debug`, `--enable-cxx-flags`, `--enable-fully-dynamic-string`, `--enable-extern-template`, `--enable-werror`, `--enable-vtable-verify`, `--enable-libstdcxx-time`, and `--enable-tls` are parsed and validated here.
- `--with-python-dir` sets `python_mod_dir`.
- `--with-gnu-ld` is parsed twice in this chunk: once for native libstdc++ linker-flag checks and once for iconv/rpath support.
- `--enable-rpath`, `--with-libiconv-prefix`, and `--with-libiconv-type` begin iconv/rpath configuration near the end of the chunk.

The generated script uses Autoconf helper APIs such as `ac_fn_c_try_compile`, `ac_fn_cxx_try_compile`, `ac_fn_c_try_link`, `ac_fn_cxx_try_link`, `ac_fn_c_try_run`, `ac_fn_c_compute_int`, `ac_fn_c_check_func`, `ac_fn_cxx_check_func`, `ac_fn_c_check_header_mongrel`, `ac_fn_cxx_check_header_mongrel`, and `ac_fn_c_check_header_compile`.

## Control Flow

The chunk begins by finalizing `ac_cv_search_gettext`; if no gettext implementation is found, `USE_NLS=no`, otherwise `LIBS` may be augmented and `_GLIBCXX_USE_NLS` is defined.

It then proceeds through mostly linear configure phases:

1. Selects allocator and C-header implementation strategy.
2. Enables/disables `long long` and wchar support, with compile probes for `wchar.h`, `wctype.h`, `mbstate_t`, and a large set of wide-character functions and constants.
3. Runs C99 support probes in C++98 mode and C++11 mode. These tests temporarily switch `ac_ext`, compiler commands, `CXXFLAGS`, `LIBS`, and sometimes `gcc_no_link`, and they detect math, complex, stdio, stdlib, wchar, inttypes, stdint, ctype, and fenv support.
4. Configures optional libstdc++ build modes: concept checks, debug flags/builds, parallel mode via `TARGET_CONFIGDIRS`, extra C++ flags, fully dynamic strings, extern templates, Python install directory, Werror, and vtable verification flags.
5. Probes OS/libc support that does not require target execution or has guarded link/run checks: `gets`, C++11 math overload correctness, obsolete `isinf`/`isnan`, C11 `uchar.h` and `char8_t` conversions, LFS, `fseeko`/`ftello`, `poll`, `S_ISREG`/`S_IFREG`, `writev`, TR1 C99 facilities, `EOF`/`SEEK_*` values, `gettimeofday`, time APIs, sleep APIs, `tmpnam`, pthread clock wait APIs, `LC_MESSAGES`, hardware concurrency APIs, and `sys/sdt.h`.
6. Checks a broad header list and defines `HAVE_*` macros for present headers, including a special compile-only check for `linux/random.h`.
7. If `GLIBCXX_IS_NATIVE` is true, performs native linker discovery and linker feature checks. It locates `ld`, determines GNU ld status/version, identifies gold/mold/Wild linkers, may add `-Wl,--gc-sections` to `SECTION_LDFLAGS`, may add `-Wl,-z,relro` and `-Wl,-O1` to `OPT_LDFLAGS`, and then probes many math/libc declarations and functions with `-fno-builtin -D_GNU_SOURCE`.
8. Probes `/dev/random` and `/dev/urandom` for `std::random_device`, with an explicit mingw target exclusion.
9. Probes TLS support through cross-compile link tests or native run tests, including static and pthread-related TLS behavior, then checks thread-exit, allocation, file, environment, time, socket, and locale functions.
10. Starts iconv support setup: computes final prefix/exec_prefix, re-detects `ld`, runs `config.rpath`, initializes `LIBICONV`, `LTLIBICONV`, `INCICONV`, rpath lists, and enters a dependency-resolution loop for `iconv`.

## State And Outputs

Important configure state assigned in this chunk includes:

- `ALLOCATOR_H`, `ALLOCATOR_NAME`, `C_INCLUDE_DIR`, `c_compatibility`.
- `enable_*` variables for C99, wchar, debug, parallel, extern templates, TLS, Werror, vtable verification, and rpath behavior.
- `DEBUG_FLAGS`, `EXTRA_CXX_FLAGS`, `python_mod_dir`, `VTV_CXXFLAGS`, `VTV_PCH_CXXFLAGS`, `VTV_CXXLINKFLAGS`, `VTV_CYGMIN_TRUE`, and `VTV_CYGMIN_FALSE`.
- `GLIBCXX_LIBS`, `SECTION_LDFLAGS`, `OPT_LDFLAGS`, `libm`, `LD`, `with_gnu_ld`, `glibcxx_gnu_ld_version`, and linker kind flags.
- iconv state: `acl_final_prefix`, `acl_final_exec_prefix`, `additional_includedir`, `additional_libdir`, `LIBICONV`, `LTLIBICONV`, `INCICONV`, `rpathdirs`, `ltrpathdirs`, `names_already_handled`, and `names_next_round`.

The chunk writes many `confdefs.h` macros. Major groups include:

- Core libstdc++ feature macros: `_GLIBCXX_USE_NLS`, `_GLIBCXX_USE_LONG_LONG`, `_GLIBCXX_USE_WCHAR_T`, `_GLIBCXX_USE_C99`, `_GLIBCXX_CONCEPT_CHECKS`, `_GLIBCXX_FULLY_DYNAMIC_STRING`.
- C99/C11/TR1 macros: `_GLIBCXX98_USE_C99_*`, `_GLIBCXX11_USE_C99_*`, `_GLIBCXX_USE_C99_*`, `_GLIBCXX_USE_C11_UCHAR_CXX11`, `_GLIBCXX_USE_UCHAR_C8RTOMB_MBRTOC8_FCHAR8_T`, `_GLIBCXX_USE_UCHAR_C8RTOMB_MBRTOC8_CXX20`.
- Header macros: `HAVE_WCHAR_H`, `HAVE_WCTYPE_H`, `HAVE_TGMATH_H`, `HAVE_COMPLEX_H`, `HAVE_FENV_H`, `HAVE_STDBOOL_H`, `HAVE_STDALIGN_H`, `HAVE_SYS_TIME_H`, `HAVE_SYS_UIO_H`, `HAVE_SYS_SDT_H`, `HAVE_LINUX_RANDOM_H`, `HAVE_XLOCALE_H`, and many generated `HAVE_<header>` macros.
- OS/libc behavior macros: `_GLIBCXX_USE_LFS`, `_GLIBCXX_USE_FSEEKO_FTELLO`, `HAVE_POLL`, `HAVE_S_ISREG`, `HAVE_S_IFREG`, `HAVE_WRITEV`, `_GLIBCXX_STDIO_EOF`, `_GLIBCXX_STDIO_SEEK_CUR`, `_GLIBCXX_STDIO_SEEK_END`, `_GLIBCXX_USE_GETTIMEOFDAY`, clock/sleep macros, pthread clock-wait macros, CPU-count macros, `_GLIBCXX_USE_DEV_RANDOM`, `_GLIBCXX_USE_RANDOM_TR1`, and `HAVE_TLS`.
- Function macros for math and libc declarations: `HAVE_ISINF`, `HAVE_ISNAN`, `HAVE_FINITE`, `HAVE_SINCOS`, `HAVE_HYPOT`, float and long-double variants, `HAVE_AT_QUICK_EXIT`, `HAVE_QUICK_EXIT`, `HAVE_STRTOLD`, `HAVE_STRTOF`, `HAVE___CXA_THREAD_ATEXIT*`, allocation functions, `_wfopen`, `secure_getenv`, `timespec_get`, `sockatmark`, and `uselocale`.

## Dependencies

This chunk depends heavily on variables and helper functions defined earlier in `configure`, including compiler settings (`CC`, `CXX`, `CPP`, `CXXCPP`, `CFLAGS`, `CXXFLAGS`, `CPPFLAGS`, `LDFLAGS`, `LIBS`), platform identifiers (`host`, `host_os`, `target_os`, `cross_compiling`), generated helpers (`as_fn_error`, `$as_echo`, `$as_tr_sh`, `$as_tr_cpp`), header cache variables, `GLIBCXX_IS_NATIVE`, `gcc_no_link`, `TARGET_CONFIGDIRS`, `toplevel_builddir`, `glibcxx_srcdir`, and Autoconf probe functions.

External tools and files used here include `sed`, `grep`/`$GREP`, `$EGREP`, `$AWK`, `$LD`, `$CC`, `$CXX`, `tr`, `config.rpath`, optional `.la` files, `/dev/random`, `/dev/urandom`, and target system headers/libraries such as `libm`, `librt`, pthreads, libc, `sys/sdt.h`, and iconv libraries.

## Risks And Edge Cases

- Many tests temporarily mutate `CFLAGS`, `CXXFLAGS`, `LIBS`, `LDFLAGS`, `ac_ext`, and compiler command variables. Most are restored locally, but edits in regenerated configure logic are high risk because a missed restore changes later probes.
- Link/run tests are guarded by `gcc_no_link`, `cross_compiling`, and `GLIBCXX_IS_NATIVE`; wrong assumptions here can abort configure with "Link tests are not allowed after GCC_NO_EXECUTABLES" or "cannot run test program while cross compiling".
- The C99/C++98 and C99/C++11 probes use strict language modes to avoid non-standard header exposure. Changing flags can incorrectly enable or suppress libstdc++ compatibility macros.
- `--enable-cheaders=c_std` intentionally errors without `--enable-cheaders-obsolete=yes`; this is a user-visible compatibility trap.
- Linker feature detection is partly heuristic. GNU ld version parsing, gold/mold/Wild identification, and `--gc-sections`/`-z relro` checks may behave differently with unusual or wrapper linkers.
- TLS detection includes static-link and pthread behavior tests; native tests can give different results from cross builds, and cross builds use a reduced link-only path.
- `/dev/random` probing is host filesystem based but special-cases mingw targets to avoid MSYS false positives.
- The iconv block sources `.la` files and consumes their `dependency_libs`; malformed or unexpected libtool archive content can affect `LIBICONV`/`LTLIBICONV` construction.

## Unresolved Cross-Chunk References

- The initial gettext search begins before line 17206; this chunk only observes the tail that sets `ac_cv_search_gettext`, updates `LIBS`, and may disable `USE_NLS`.
- Several cache variables and header results are consumed from earlier chunks, including base compiler/header discovery and initial `ac_cv_header_*` values.
- The native linker/libtool context likely begins before this range; this chunk repeats or depends on prior libtool setup for `LD`, `with_gnu_ld`, and related cache variables.
- The iconv dependency-resolution loop continues after line 27120. Final decisions about `LIBICONV`, `LTLIBICONV`, `INCICONV`, rpath flags, link tests, and resulting `HAVE_ICONV`-style macros or substitutions are outside this chunk.
