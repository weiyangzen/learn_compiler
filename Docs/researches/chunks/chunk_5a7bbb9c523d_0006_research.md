# Chunk Research: chunk_5a7bbb9c523d_0006

Source: `sources/gcc/libstdc++-v3/configure`
Line range: 47936-57808

## Scope

This chunk is a generated Autoconf shell segment from `libstdc++-v3/configure`. It starts in the middle of math library feature probing and proceeds through many libstdc++ configuration decisions: unwind support, Linux futexes, symbol versioning, ABI options, long-double compatibility, target instruction support, randomness APIs, resource-limit tests, gthreads, Filesystem TS, libbacktrace/stacktrace, Networking TS, exception ABI history, exception pool flags, time-zone database support, several newer C++ library facility probes, documentation build tooling, install-directory calculation, makefile/configuration target registration, cache writing, and the beginning of `config.status` generation.

## APIs And Feature Checks

The first part continues generated math-function checks. It probes C++ declarations for float functions such as `powf`, `sqrtf`, `sincosf`, and `finitef`, and long-double functions such as `acosl`, `asinl`, `atanl`, `cosl`, `sinl`, `tanl`, `coshl`, `sinhl`, `tanhl`, `ceill`, `floorl`, `isnanl`, `isinfl`, `atan2l`, `expl`, `fabsl`, `fmodl`, `frexpl`, `hypotl`, `ldexpl`, `logl`, `log10l`, `modfl`, `powl`, `sqrtl`, `sincosl`, and `finitel`. Successful declaration probes are followed by function-availability checks via `ac_fn_c_check_func`, producing `HAVE_*` macros in `confdefs.h`. Some snippets include `<ieeefp.h>` when `HAVE_IEEEFP_H` is set.

The chunk also checks C library declarations for `at_quick_exit`, `quick_exit`, `strtold`, and `strtof` after temporarily setting `CXXFLAGS='-fno-builtin -D_GNU_SOURCE'`.

The VxWorks target branch hard-defines many float math macros (`HAVE_ACOSF`, `HAVE_ASINF`, `HAVE_ATAN2F`, `HAVE_ATANF`, `HAVE_CEILF`, `HAVE_COSF`, `HAVE_COSHF`, `HAVE_EXPF`, `HAVE_FABSF`, `HAVE_FLOORF`, `HAVE_FMODF`, `HAVE_HYPOT`, `HAVE_LOG10F`, `HAVE_LOGF`, `HAVE_POWF`, `HAVE_SINF`, `HAVE_SINHF`, `HAVE_SQRTF`, `HAVE_TANF`, `HAVE_TANHF`). It then uses C compile tests that take function addresses, after `#undef` of the probed name, for long-double functions and selected float helpers (`ldexpf`, `modff`, `hypotf`, `frexpf`).

Later checks define or set:

- `HAVE_GETIPINFO` for `_Unwind_GetIPInfo`, based on `--with-system-libunwind`, target, and Darwin version.
- `HAVE_LINUX_FUTEX` from `--enable-linux-futex`, target OS, `SYS_gettid`, `SYS_futex`, and optional NPTL/pthread checks.
- `CXXFILT` by searching for GNU `c++filt` or `gc++filt`.
- Symbol-versioning macros such as `_GLIBCXX_SYMVER`, `_GLIBCXX_SYMVER_GNU`, `_GLIBCXX_SYMVER_GNU_NAMESPACE`, `_GLIBCXX_SYMVER_DARWIN`, `_GLIBCXX_SYMVER_SUN`, `HAVE_AS_SYMVER_DIRECTIVE`, and `HAVE_SYMVER_SYMBOL_RENAMING_RUNTIME_SUPPORT`.
- `_GLIBCXX_SIZE_T_IS_UINT` and `_GLIBCXX_PTRDIFF_T_IS_INT` using `-Werror` compile tests.
- `_GLIBCXX_HAS_GTHREADS`, `_GTHREAD_USE_MUTEX_TIMEDLOCK`, and `_GLIBCXX_USE_PTHREAD_RWLOCK_T`.
- Filesystem-related macros such as `HAVE_STRUCT_DIRENT_D_TYPE`, `_GLIBCXX_USE_CHMOD`, `_GLIBCXX_USE_MKDIR`, `_GLIBCXX_USE_CHDIR`, `_GLIBCXX_USE_GETCWD`, `_GLIBCXX_USE_REALPATH`, `_GLIBCXX_USE_UTIMENSAT`, `_GLIBCXX_USE_UTIME`, `_GLIBCXX_USE_LSTAT`, `_GLIBCXX_USE_ST_MTIM`, `_GLIBCXX_USE_FCHMOD`, `_GLIBCXX_USE_FCHMODAT`, `HAVE_LINK`, `HAVE_LSEEK`, `HAVE_READLINK`, `HAVE_SYMLINK`, `HAVE_TRUNCATE`, `_GLIBCXX_USE_COPY_FILE_RANGE`, `_GLIBCXX_USE_SENDFILE`, `HAVE_FDOPENDIR`, `HAVE_DIRFD`, `HAVE_OPENAT`, and `HAVE_UNLINKAT`.
- Backtrace and stacktrace settings including `BACKTRACE_CPPFLAGS`, `FORMAT_FILE`, `BACKTRACE_ELF_SIZE`, `VIEW_FILE`, `ALLOC_FILE`, `BACKTRACE_SUPPORTED`, `BACKTRACE_USES_MALLOC`, `BACKTRACE_SUPPORTS_THREADS`, and `HAVE_STACKTRACE`.
- Networking TS headers and `HAVE_O_NONBLOCK`.
- `_GLIBCXX_MANGLE_SIZE_T` after detecting the ABI mangling code for `size_t`.
- `HAVE_EXCEPTION_PTR_SINCE_GCC46` for targets where `std::exception_ptr` ABI support dates back to GCC 4.6.
- EH pool flags from `--enable-libstdcxx-static-eh-pool` and `--with-libstdcxx-eh-pool-obj-count`.
- Time-zone support macros `_GLIBCXX_ZONEINFO_DIR` and `_GLIBCXX_STATIC_TZDATA`.
- Facility-specific macros for `tm_zone`, cacheline alignment, `init_priority`, `_get_osfhandle`, `nl_langinfo_l`, debugger detection, and `std::print` stdio locking.

Documentation tooling checks locate `makeinfo`, `doxygen`, `dot`, `xmlcatalog`, `xsltproc`, `xmllint`, `dblatex`, and `pdflatex`, then set Automake conditional variables for info, epub, XML, HTML, man, and PDF documentation builds.

## Control Flow

The chunk is mostly linear Autoconf-generated shell with repeated patterns:

1. Print a checking message.
2. Use cached `*_cv_*` values when available.
3. Generate `conftest` source from `confdefs.h` plus a probe body.
4. Compile, link, preprocess, or inspect the generated object.
5. Remove temporary files.
6. Emit results and append `#define` entries to `confdefs.h`.

Target and option branches create the main control-flow structure:

- A preceding target `case` continues into this range and includes a `*-vxworks*` arm, a fallback `*) as_fn_error "No support for this host/target combination."`, and a post-case long-double override controlled by the literal test `long_double_math_on_this_cpu`.
- `--with-system-libunwind` influences `_Unwind_GetIPInfo`.
- `--enable-linux-futex` accepts `yes`, `no`, or `default`; on Linux-like targets, `default` begins disabled and can become enabled after syscall and pthread/NPTL checks.
- `--enable-symvers` accepts `yes`, `no`, `gnu`, `gnu-versioned-namespace`, `darwin`, `darwin-export`, or `sun`. The effective value is rewritten based on linker type, target OS, shared library settings, `CXXFILT`, and shared `libgcc_s` availability.
- `--enable-libstdcxx-visibility`, `--enable-libstdcxx-dual-abi`, `--with-default-libstdcxx-abi`, long-double target cases, and `--enable-libstdcxx-threads` each mutate follow-on conditional variables.
- Filesystem TS support defaults by target OS and requires `dirent.h`.
- Backtrace support defaults from `is_hosted`, excludes some hosts such as AVR, and disables itself if the object file format cannot be classified as ELF or PE/COFF.
- Zoneinfo defaults vary by target OS and target pointer width; explicit `--with-libstdcxx-zoneinfo` values can force disk, static, both, or no support.
- CET support is limited to x86 Linux hosts and depends on `--enable-cet`, `-fcf-protection`, SSE2, and `setssbsy` assembler support.
- The final part writes cache data, computes install paths, registers `ac_config_files` and `ac_config_commands`, validates Automake conditionals, and begins emitting the generated `config.status` script.

## State Mutations

Important state mutated in this chunk includes:

- `confdefs.h`, via many `#define` appends.
- Cached probe variables such as `glibcxx_cv_func_*_use`, `ac_cv_func_*`, `glibcxx_cv_*`, and `ac_cv_*`.
- Compiler mode variables: repeated switches between C++ mode (`ac_ext=cpp`, `CXX`, `CXXFLAGS`) and C mode (`ac_ext=c`, `CC`, `CFLAGS`).
- Saved and restored flags: `LIBS`, `CXXFLAGS`, `CFLAGS`, `CPPFLAGS`, and target-specific variables such as `HWCAP_CFLAGS`, `BACKTRACE_CPPFLAGS`, `CET_FLAGS`, `EXTRA_CXX_FLAGS`, and `EXTRA_CFLAGS`.
- Feature booleans: `enable_linux_futex`, `enable_symvers`, `enable_libstdcxx_visibility`, `enable_libstdcxx_dual_abi`, `default_libstdcxx_abi`, `glibcxx_cxx11_abi`, `glibcxx_cxx98_abi`, `ac_ldbl_compat`, `ac_ldbl_alt128_compat`, `enable_libstdcxx_filesystem_ts`, `enable_libstdcxx_backtrace`, `embed_zoneinfo`, and documentation build variables.
- Installation and substitution variables: `SYMVER_FILE`, `libtool_VERSION`, `port_specific_symbol_files`, `LONG_DOUBLE_*FLAGS`, `EH_POOL_FLAGS`, `GLIBCXX_INCLUDES`, `TOPLEVEL_INCLUDES`, `WARN_FLAGS`, `gxx_include_dir`, `glibcxx_toolexecdir`, `glibcxx_toolexeclibdir`, `ATOMICITY_SRCDIR`, `OS_INC_SRCDIR`, and related `*_SRCDIR` values.
- Automake conditional pairs such as `ENABLE_SYMVERS_TRUE/FALSE`, `ENABLE_FILESYSTEM_TS_TRUE/FALSE`, `ENABLE_BACKTRACE_TRUE/FALSE`, `BUILD_INFO_TRUE/FALSE`, and many others.
- `ac_config_files`, `ac_config_commands`, `CONFIG_STATUS`, and temporary cache/configuration files.

## Dependencies

This chunk depends on Autoconf helper functions and variables established earlier, including `ac_fn_cxx_try_compile`, `ac_fn_c_try_compile`, `ac_fn_cxx_try_link`, `ac_fn_c_try_link`, `ac_fn_c_check_func`, `ac_fn_cxx_check_header_mongrel`, `ac_fn_c_check_header_mongrel`, `ac_fn_c_check_decl`, `ac_fn_c_compute_int`, `as_fn_error`, `as_fn_append`, `$as_echo`, `$as_tr_cpp`, `$as_tr_sh`, `$EGREP`, `$AWK`, and many Libtool substitution variables.

It also depends on earlier target/configuration state: `target`, `target_os`, `host`, `build`, `with_gnu_ld`, `glibcxx_gnu_ld_version`, `glibcxx_ld_is_gold`, `glibcxx_ld_is_mold`, `glibcxx_ld_is_wild`, `enable_shared`, `gcc_no_link`, `cross_compiling`, `GLIBCXX_IS_NATIVE`, `is_hosted`, `target_thread_file`, `atomic_builtins_link_tests`, `with_target_subdir`, `CANADIAN`, `abi_baseline_pair`, `glibcxx_srcdir`, `glibcxx_builddir`, `toplevel_srcdir`, `toplevel_builddir`, and many directory selector variables from target configuration.

External tools and headers/libraries are tested directly: compilers, assembler, linker, `getconf`, `grep`, `sed`, `c++filt`, `makeinfo`, DocBook tools, `libm`, pthreads, system headers such as `<math.h>`, `<stdlib.h>`, `<sys/syscall.h>`, `<unistd.h>`, `<pthread.h>`, `<sys/resource.h>`, `<dirent.h>`, `<sys/stat.h>`, `<link.h>`, `<windows.h>`, `<tlhelp32.h>`, `<fcntl.h>`, `<langinfo.h>`, `<sys/ptrace.h>`, and `<stdio.h>`.

The generated `config.status` output depends on large substitution lists (`ac_subst_vars`, Libtool variables, `CONFIG_FILES`, `CONFIG_HEADERS`, `CONFIG_COMMANDS`) whose full definitions are outside this chunk.

## Risks And Edge Cases

- Many tests use compile-only probes when `gcc_no_link=yes`; this can report declarations as usable even when the target library lacks a working symbol. Other paths intentionally error if a link test is attempted after `GCC_NO_EXECUTABLES`.
- Feature decisions are target-sensitive and generated; changing one earlier variable such as `target_os`, `with_gnu_ld`, `enable_shared`, `target_thread_file`, or `is_hosted` can cascade through symbol versioning, ABI checks, threads, filesystem, backtrace, and documentation conditionals.
- The VxWorks branch hard-defines many float math macros before probing long-double declarations, which may differ from the generic declaration-plus-link pattern used earlier.
- The Linux futex default path enables futex support after syscall and pthread checks, but the warning path still sets `enable_linux_futex=yes`; this intentionally trusts the user/system but can create compile/runtime assumptions on unusual libc/kernel combinations.
- Symbol versioning is fragile: it depends on shared `libgcc_s`, linker family/version, GNU `c++filt` for Sun style, `.symver` assembler support, and platform runtime behavior.
- Backtrace support relies on parsing object files with `../libbacktrace/filetype.awk`; unknown output formats disable backtrace support and select `unknown.lo`.
- Filesystem probes call functions with placeholder invalid paths or descriptors in link/compile tests. They check availability/signatures, not runtime semantics.
- `copy_file_range` and `sendfile` are constrained by target OS cases, but the probes do not verify cross-filesystem or kernel behavior beyond linkability.
- Time-zone support assumes conventional `tzdata.zi` locations on native builds and warns rather than failing if the file is missing.
- Documentation conditionals use tool presence and stylesheet tests; the `ac_cv_prog_*` values are set to `yes`/`no` rather than full paths for several tools, while `MAKEINFO` can become the `missing makeinfo` wrapper.
- The cache-writing block explicitly discards variables containing newlines and rewrites the cache file with shell quoting assumptions; malformed cache values can affect later rechecks.
- This chunk begins generating `config.status` but does not include the complete generated script, so later file instantiation behavior continues outside the requested range.

## Unresolved Cross-Chunk References

- The chunk starts after earlier math probes, so the originating target `case`, saved `LIBS`/`CXXFLAGS`, and earlier float/double feature checks must be read from preceding chunks.
- Definitions and initial values for `long_double_math_on_this_cpu`, `atomic_builtins_link_tests`, `enable_float128`, `enable_libstdcxx_allocator_flag`, `enable_cheaders`, `c_compatibility`, `enable_libstdcxx_pch`, `enable_werror`, `enable_vtable_verify`, `python_mod_dir`, `abi_baseline_pair`, `tmake_file`, and directory selector variables come from earlier configure logic.
- The complete `config.status` body, substitution processing, `generate-headers` command implementation, and final invocation of `config.status` continue after line 57808.
- The relationship between generated `configure` code and source macros in `configure.ac`/`.m4` files is outside this chunk; this report describes the generated shell behavior visible here.
