# Chunk Research: chunk_b1c5d19ef622_0002

Source path: `sources/gcc/gcc/configure`  
Line range: 9074-18484

## Scope

This chunk is a generated Autoconf/libtool section in GCC's `configure` script. It starts at the tail of the Python 3 probe, runs a broad set of host/build/tool/header/function/library checks, sources GCC build/host/target configuration fragments, emits generated headers such as `configargs.h` and `plugin-version.h`, configures NLS/gettext support, derives many Makefile substitution variables, and enters libtool setup through the beginning of the `--enable-static` option block.

## APIs And Probes

- Program discovery:
  - Selects `NM` and `AR`, preferring in-tree binutils only when `build == host` and matching source/build directories exist; otherwise falls back to PATH lookup or `missing`.
  - Chooses `doc_build_sys` as `sphinx` when `sphinx-build` is available, otherwise `texinfo`.
  - Later searches for `LD`, `MSGFMT`, `GMSGFMT`, `XGETTEXT`, `MSGMERGE`, `SED`, `FGREP`, `OBJDUMP`, `LLVM_CONFIG`, `STRIP`, `RANLIB`, and Darwin tools `DSYMUTIL`, `NMEDIT`, `LIPO`, `OTOOL`, `OTOOL64`.
- Compiler/preprocessor APIs:
  - Uses Autoconf helpers such as `ac_fn_cxx_try_compile`, `ac_fn_cxx_try_link`, `ac_fn_cxx_try_run`, `ac_fn_cxx_try_cpp`, `ac_fn_cxx_check_header_preproc`, `ac_fn_cxx_check_func`, `ac_fn_cxx_check_type`, `ac_fn_cxx_check_decl`, plus C-mode `ac_fn_c_try_link` and `ac_fn_c_check_header_preproc` inside libtool/Darwin checks.
  - Validates C++ preprocessor behavior by requiring success on a valid header test and failure on `#include <ac_nonexistent.h>`.
- Header/type/function probes:
  - Defines `STDC_HEADERS`, `TIME_WITH_SYS_TIME`, `STRING_WITH_STRINGS`, `HAVE_SYS_WAIT_H`, `GWINSZ_IN_SYS_IOCTL`, many `HAVE_*_H` header macros, `HAVE_UNORDERED_MAP`, `HAVE_TR1_UNORDERED_MAP`, and `HAVE_EXT_HASH_MAP`.
  - Detects or synthesizes `CHAR_BIT`, endianness (`WORDS_BIGENDIAN` or `AC_APPLE_UNIVERSAL_BUILD`), `ssize_t`, `caddr_t`, `pid_t`, `sighander_t`, `rlim_t`, `struct tms`, and `clock_t`.
  - Checks common libc/system calls and macros: `times`, `clock`, `kill`, `getrlimit`, `setrlimit`, `getrusage`, `gettimeofday`, `mmap`, `munmap`, `msync`, `madvise`, `mallinfo`, `mallinfo2`, `fstatat`, `getauxval`, `clock_gettime`, `memrchr`, many unlocked stdio functions, `fork`, `vfork`, `F_SETLKW`, `O_CLOEXEC`, `O_NONBLOCK`, `personality(ADDR_NO_RANDOMIZE)`, `_locking(_LK_LOCK)`, AF_UNIX/AF_INET6 networking, and `mkdir` arity.
- Library/package probes:
  - Finds collect2 support libraries for `ldopen`, Ada Alpha `exc_resume` via `-lexc`, Solaris/SPARC `kstat_open` via `-lkstat`, `ldexp` via `-lm`, `dlopen` via `-ldl`, `clock_gettime` via `-lrt`, and Windows registry `RegOpenKeyExA` via `-ladvapi32`.
  - Processes `--with-zstd`, `--with-zstd-include`, and `--with-zstd-lib`, then checks `ZSTD_compress` and `zstd.h` version `>= 1.3.0`.
  - Performs a full `libiconv` discovery path using `--with-libiconv-prefix` and `--with-libiconv-type`, verifies linkability and runtime behavior of `iconv`, defines `HAVE_ICONV` and `ICONV_CONST`, and records `LIBICONV`, `LTLIBICONV`, `INCICONV`, and `LIBICONV_DEP`.
  - Performs gettext/NLS discovery, including optional sibling `../gettext/uninstalled-config.sh`, bundled `AM_GNU_GETTEXT` logic, macOS CoreFoundation/CoreServices locale helpers, GNU gettext in libc/libintl, catalog enumeration, and `INTLLIBS`.
- Libtool/bootstrap probes:
  - Initializes libtool metadata (`ltmain`, quote substitutions, `ECHO`, `SED`, `FGREP`, `LD`, `NM`, `OBJDUMP`, archive commands).
  - Detects command-line length limits, shell XSI/`+=` support, reload linker flags, dependent-library recognition method, LTO plugin support for `ar`/`ranlib`, symbol extraction pipeline from `nm`, host ABI-specific linker flags, and Darwin shared-library flags.

## Control Flow

- The first branch completes Python 3 availability handling from the prior chunk: if the modern Python 3 check failed, `PYTHON` is replaced with the `missing python3` wrapper and `HAVE_PYTHON=no`; otherwise `HAVE_PYTHON=yes`.
- Tool selection follows a consistent Autoconf pattern: honor user-provided variables, otherwise search `$PATH`, cache results in `ac_cv_*`, and assign public variables such as `NM`, `AR`, `LD`, `MSGFMT`, or `OBJDUMP`.
- Header and function checks compile, preprocess, link, or run small temporary programs, write results to `confdefs.h`, and clean `conftest*` outputs after each probe.
- Several runtime checks are guarded by `cross_compiling`:
  - `ctype` semantics, endianness, `mbstowcs`, `fork`, `vfork`, and iconv behavior either run test binaries or fall back to host-based guesses/assumptions.
  - Cross `fork` defaults to yes except for known dummy implementations on AmigaOS and DJGPP.
- Memory mapping capability is decided by first requiring `sys/mman.h` and `mmap`, then using host OS blacklists for file-backed mappings, `/dev/zero`, and `MAP_ANON(YMOUS)`.
- GCC target configuration is sourced in order: `config.build`, `config.host`, then `config.gcc`. Variables set by these fragments drive defaults for `tm_file`, `md_file`, `out_file`, `tmake_file`, thread model, machine headers, collect2 behavior, target headers, and Makefile fragments.
- If `host != build`, this chunk recursively runs `configure` in a temporary `build.$$` subdirectory using build compilers and generator-safe flags, then renames the nested `auto-host.h` to `auto-build.h`.
- NLS control flow first decides whether NLS is requested, validates gettext tools, uses an in-tree gettext config when present, otherwise performs bundled gettext/libintl/iconv discovery, and may force `USE_NLS=no` if no usable gettext implementation exists.
- Libtool control flow begins after GCC cross/build header setup. It initializes generic libtool variables, probes host-specific linker/tool behavior, and ends this chunk immediately after the start of `--enable-static` handling, leaving the rest of libtool shared/static configuration to later lines.

## State And Outputs

- Cache variables populated in this range include many `ac_cv_*`, `gcc_cv_*`, `am_cv_*`, `gt_cv_*`, `acl_cv_*`, and `lt_cv_*` results. These cache variables prevent duplicate probes and feed later Makefile/config header substitutions.
- `confdefs.h` receives numerous definitions, including but not limited to:
  - Portability macros: `STDC_HEADERS`, `TIME_WITH_SYS_TIME`, `STRING_WITH_STRINGS`, `CHAR_BIT`, `WORDS_BIGENDIAN`, `HAVE_*`, `HAVE_DECL_*`, `HAVE_WORKING_FORK`, `HAVE_WORKING_VFORK`, `vfork fork`, `MKDIR_TAKES_ONE_ARG`.
  - Feature macros: `HAVE_ZSTD_H`, `HAVE_ICONV`, `ICONV_CONST`, `ENABLE_NLS`, `HAVE_GETTEXT`, `HAVE_DCGETTEXT`, `HAVE_AF_UNIX`, `HAVE_AF_INET6`, `DEFAULT_USE_CXA_ATEXIT`, `CONFIG_SJLJ_EXCEPTIONS`.
  - GCC/platform macros: `HAVE_GNU_LD`, `HAVE_GNU_AS`, `LTOPLUGINSONAME`, `MINGW_DOWILDCARD`, `MINGW_DEFAULT_LARGE_ADDR_AWARE`, `USE_MINGW64_LEADING_UNDERSCORES`, `ENABLE_WIN32_REGISTRY`, `WIN32_REGISTRY_KEY`.
- Public shell variables established or mutated include `PYTHON`, `HAVE_PYTHON`, `NM`, `AR`, `doc_build_sys`, `CXXCPP`, `CXXDEPMODE`, `COLLECT2_LIBS`, `GNAT_LIBEXC`, `EXTRA_GCC_LIBS`, `LDEXP_LIB`, `DL_LIB`, `ZSTD_*`, `LIBICONV`, `LTLIBICONV`, `INCICONV`, `LIBICONV_DEP`, `LIBINTL`, `LTLIBINTL`, `INCINTL`, `INTLLIBS`, `USE_NLS`, `CATALOGS`, `LINGUAS`, `thread_file`, `tm_file`, `host_xm_file`, `build_xm_file`, `xm_file`, `CROSS`, `ALL`, `SYSTEM_HEADER_DIR`, `BUILD_SYSTEM_HEADER_DIR`, `inhibit_libc`, `BUILD_*`, `STMP_FIXINC`, `collect2`, `plugin_option`, `AR_FLAGS`, `old_archive_cmds`, and many `lt_*` libtool variables.
- Generated files written by this chunk:
  - `configargs.h`, embedding escaped top-level configure arguments, the selected thread model, and default options.
  - `plugin-version.h`, embedding GCC base version, datestamp, dev phase, revision, and configuration arguments for plugin version checks.
  - `auto-build.h`, only in `host != build` recursion flow.
- `ac_config_commands` is appended with `depdir`, `gccdepdir`, and later gettext's `default-1`.

## Dependencies

- Depends on earlier configure state:
  - Compiler and tool variables such as `CC`, `CXX`, `CFLAGS`, `CXXFLAGS`, `CPPFLAGS`, `LDFLAGS`, `LIBS`, `GCC`, `build`, `host`, `target`, `host_os`, `host_cpu`, `target_os`, `srcdir`, `ac_aux_dir`, `PATH_SEPARATOR`, `ac_executable_extensions`, `ac_ext`, and Autoconf helper functions.
  - Prior option parsing for `--enable-*` and `--with-*` variables such as `enable_threads`, `enable_initfini_array`, `enable___cxa_atexit`, `enable_languages`, `with_sysroot`, `with_build_sysroot`, `with_newlib`, `with_headers`, `with_gnu_ld`, `with_zstd`, `with_libiconv_prefix`, and `enable_nls`.
  - Earlier target/tool decisions such as `gnu_ld`, `gas`, `dwarf2`, `native_system_header_dir`, `configured_native_system_header_dir`, `TARGET_SYSTEM_ROOT`, `coverage_flags`, and build compiler variables.
- Depends on source-tree files:
  - `../binutils/nm.c`, `../binutils/ar.c`, `../binutils` build directory, `../missing`, `depcomp`, `config.rpath`, `config.build`, `config.host`, `config.gcc`, `BASE-VER`, `DEV-PHASE`, `DATESTAMP`, optional `REVISION`, optional `../gettext/uninstalled-config.sh`, `po/*.po`, `po/*.gmo`, target `config/*` files, and `../include/ansidecl.h`.
- Depends on host tools/libraries:
  - Shell, compiler/preprocessor/linker, `sed`, `grep`/`fgrep`, `sort`, `uniq`, `file`, `make`, `tr`, `install`, gettext tools, binutils tools, optional LLVM/Clang LTO plugins, optional zstd/libiconv/libintl/CoreFoundation/CoreServices libraries, and platform headers/libraries.

## Risks And Edge Cases

- Many checks are host-OS guesses rather than executable proofs under cross-compilation. Endianness, `fork`, `vfork`, `mbstowcs`, `iconv`, and mmap behavior can be misdetected for unusual targets unless cache variables are preseeded.
- The generated script temporarily mutates global `LIBS`, `CFLAGS`, `CXXFLAGS`, `CPPFLAGS`, `LDFLAGS`, `LD`, `AR`, and related variables. Most blocks save and restore them, but later logic relies on the intentional final mutations, especially for libiconv/gettext and libtool.
- Recursive configure for `host != build` assumes the nested configure can run cleanly with build compilers and that `GMPINC="" CPPFLAGS=... -DGENERATOR_FILE` prevents accidental use of host headers.
- The libiconv/libintl discovery logic sources `.la` files and consumes their `dependency_libs`; malformed or stale libtool archives can inject bad search paths or dependencies.
- The gettext catalog loop uses shell glob filtering and substring matching against `LINGUAS`; unusual language names or paths could select catalogs unexpectedly.
- LTO plugin setup rewrites `AR` and `RANLIB` to include `--plugin` when supported. This is sensitive to `CC --print-prog-name`, `CC --print-file-name`, clang-vs-gcc plugin naming, and archive tool support.
- The chunk contains generated Autoconf shell that uses temporary files in the current build directory (`conftest*`, `.tst`, `build.$$`). Interrupted runs can leave residue, though normal paths clean most files.
- The chunk ends mid-libtool option setup at `--enable-static`; state such as `enable_shared`, `enable_dlopen`, and `enable_win32_dll` is only partially consumed here.

## Unresolved Cross-Chunk References

- The initial Python 3 result is inherited from earlier lines before 9074, including how `gcc_cv_prog_python3_modern`, `PYTHON`, and `ac_aux_dir` were established.
- Later configure lines after 18484 continue `--enable-static` handling and the rest of libtool generation, so final values for static/shared library support, `LIBTOOL`, and libtool output files are not fully determined in this chunk.
- `config.build`, `config.host`, and `config.gcc` are sourced but not included here; their assignments to `build_xm_file`, `host_xm_file`, `tm_file`, `thread_file`, `extra_options`, `host_lto_plugin_soname`, `host_can_use_collect2`, and many target-specific variables are external to this chunk.
- `configure_default_options`, `TOPLEVEL_CONFIGURE_ARGUMENTS`, `gt_needs`, `PACKAGE`, `nls_cv_use_gnu_gettext`, `omp_device_property_tmake_file`, and numerous target variables are consumed here but defined elsewhere.
- `ac_config_commands` entries added here are executed by later `config.status` logic outside this range.
