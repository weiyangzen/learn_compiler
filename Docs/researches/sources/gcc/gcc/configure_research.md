# Research: sources/gcc/gcc/configure

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_8159803c99d7_0001: lines 1-9073
- chunk_b1c5d19ef622_0002: lines 9074-18484
- chunk_5c032ff1dbd3_0003: lines 18485-26683
- chunk_cfc89eb8985b_0004: lines 26684-35179
- chunk_a3ccbf3ae3fc_0005: lines 35180-36902

## Synthesized Findings

### chunk_8159803c99d7_0001 lines 1-9073

# Chunk Research: chunk_8159803c99d7_0001

Source path: `sources/gcc/gcc/configure`
Line range: 1-9073

## Scope

This chunk covers the beginning of GCC's generated Autoconf `configure` script through the early "Checks for other programs" phase. It includes M4sh bootstrap code, generic Autoconf option parsing and probe helpers, GCC-specific build/host/target setup, initial compiler and tool discovery, core C/C++ feature probes, configuration of warning/checking modes, several target feature defaults, and the start of documentation/tooling program checks. The chunk ends inside the Python 3 version check; subsequent action for the Python result continues after this line range.

## APIs and Entry Points

- Script entry point: the shell script starts at line 1 and runs directly under `/bin/sh` or re-executes with `CONFIG_SHELL` when a better shell is needed.
- Public command-line interface: the parser recognizes standard Autoconf options such as `--help`, `--version`, `--prefix`, `--build`, `--host`, `--target`, `--cache-file`, `--srcdir`, `--enable-*`, `--disable-*`, `--with-*`, and `--without-*`.
- GCC-specific user options registered in `ac_user_opts` include local/sysroot directories, linker/assembler paths, generated files in srcdir, checking/coverage/valgrind controls, multilib/multiarch, decimal/fixed point, threads/TLS, analyzer, Objective-C GC, shared/gcov, package metadata URLs, languages, offload/multilib/picolibc-related options, libtool-related toggles, plugin/host-shared/PIE/libgdiagnostics/CET options, and several target defaults.
- Public environment override variables in `ac_precious_vars` include `CC`, `CFLAGS`, `LDFLAGS`, `LIBS`, `CPPFLAGS`, `CXX`, `CXXFLAGS`, `CCC`, `CXXCPP`, `CPP`, `GMPLIBS`, `GMPINC`, `ISLLIBS`, and `ISLINC`.
- Generated shell helper functions in this chunk provide reusable probe APIs:
  - `as_fn_unset`, `as_fn_set_status`, `as_fn_exit`, `as_fn_mkdir_p`, `as_fn_executable_p`, `as_fn_append`, `as_fn_arith`, `as_fn_error`.
  - C/C++ probe helpers: `ac_fn_c_try_compile`, `ac_fn_cxx_try_compile`, `ac_fn_cxx_try_cpp`, `ac_fn_c_try_cpp`, `ac_fn_cxx_try_run`, `ac_fn_cxx_try_link`, `ac_fn_c_try_link`, header/type/function/declaration check helpers, fixed-width integer type discovery helpers, and compile-time integer computation.

## Control Flow

- Lines 1-567 perform M4sh initialization:
  - Normalize shell behavior for zsh/POSIX mode.
  - Build portable echo/printf behavior.
  - Locate the script path, sanitize troublesome environment variables, set locale variables, remove `CDPATH`, and possibly re-exec using `CONFIG_SHELL`.
  - Define portable helpers and discover shell/tool primitives such as `expr`, `basename`, `dirname`, symlink command, `mkdir -p`, and executable tests.
- Lines 568-1094 initialize Autoconf state:
  - Set package metadata, `ac_unique_file=tree.cc`, default include block, substitution variables, substitution files, supported user options, and precious variables.
- Lines 1095-1626 parse command-line options and validate initial paths:
  - Handles abbreviated Autoconf options, `--enable/--disable`, `--with/--without`, environment assignments, obsolete aliases, unknown option handling, absolute directory validation, initial cross-compiling inference, working directory validation, `srcdir` discovery, and preservation of precious variables for cache validation.
- Lines 1627-2042 emit `--help`, `--help=recursive`, and `--version` output, then exit if requested.
- Lines 2043-3065 define generated Autoconf C/C++ test helpers. These are later invoked throughout the rest of configure for compilation, preprocessing, linking, runtime execution, headers, functions, declarations, types, sizes, and integer type synthesis.
- Lines 3066-3394 open `config.log`, record platform/PATH information, canonicalize configure arguments, install cleanup traps, initialize `confdefs.h`, load site/cache files, and reject incompatible cache reuse when precious variables changed.
- Lines 3395-3919 begin GCC-specific main configuration:
  - Set C probe commands and `auto-host.h:config.in`.
  - Read `BASE-VER` into `gcc_version`.
  - Find aux scripts (`install-sh`, `config.guess`, `config.sub`) and canonicalize build/host/target triplets.
  - Compute noncanonical names and build/host/target subdirectories.
  - Apply program name transforms.
  - Reject unsafe `LIBRARY_PATH` and `GCC_EXEC_PREFIX` values containing current-directory entries.
  - Configure local prefix, native system header dir, build sysroot, target sysroot, C++ header paths, libc++ alternate header path and `ENABLE_STDLIB_OPTION`, user-visible cpp install dir, and generated-file-in-srcdir behavior.
- Lines 3920-4112 configure default linker, dsymutil, assembler, and windres:
  - `--with-gnu-ld`, `--with-ld`, Darwin `ld64`/`dsymutil` defaults, `DEFAULT_LINKER`, `DEFAULT_DSYMUTIL`, `DEFAULT_ASSEMBLER`, and `DEFAULT_WINDRES` are validated and emitted to `confdefs.h` when specified.
- Lines 4113-5791 discover and test host compilers:
  - Locate `CC` using host-prefixed `gcc`/`cc`, unprefixed `gcc`/`cc`, and `cl.exe` fallback.
  - Verify C compiler version, executable creation, executable suffix, run capability/cross-compiling, object suffix, GNU-ness, `-g`, and C89 mode.
  - Locate `CXX`, verify C++ compiler version, GNU-ness, and `-g`.
  - Locate Ada tools `gnatbind` and `gnatmake`; compile a small Ada file using `CC` to compute `have_gnat`.
  - Locate `gdc`; compile a small D file to compute `have_gdc`.
  - Switch primary configure tests to the C++ compiler, strip optimization flags from `CFLAGS`/`CXXFLAGS` outside bootstrap `prev-gcc/xgcc`, and compute `PICFLAG_FOR_TARGET`.
- Lines 5792-7568 perform core host feature probes:
  - Discover working `CXXCPP`, `GREP`, and `EGREP`.
  - Check ANSI headers, standard headers, Minix headers, and feature-test macros (`__EXTENSIONS__`, `_ALL_SOURCE`, `_GNU_SOURCE`, `_POSIX_PTHREAD_SEMANTICS`, `_TANDEM_SOURCE`).
  - Discover working `CPP`.
  - Check `inline`.
  - Enable large-file support unless disabled, including `_FILE_OFFSET_BITS`, `_LARGE_FILES`, and AIX `HOST_STAT_FOR_64BIT_INODES`.
  - Compute sizes for `ino_t`, `dev_t`, `void *`, `short`, `int`, `long`, and optionally `long long`.
  - Synthesize or confirm fixed-width signed and unsigned integer types, `intmax_t`, `intptr_t`, `uintmax_t`, and `uintptr_t`.
  - Require both `int64_t` and `uint64_t`, detect whether `int64_t` is `long` or `long long`, and check for `std::swap` in `<utility>`.
- Lines 7569-8294 configure warnings, checking, coverage, and valgrind behavior:
  - Derive supported loose/strict C++ warnings and C-only warning sets.
  - Optionally add `-Werror`.
  - Export `warn_cflags` and `warn_cxxflags` only for GCC.
  - Probe no-exception/no-RTTI/unwind-table flags.
  - Parse `--enable-checking` categories and emit many `ENABLE_*_CHECKING` macros plus `TREECHECKING`.
  - If valgrind checking or annotations are requested, locate `valgrind`, verify `valgrind/memcheck.h`, and emit valgrind-related defines.
  - Parse `--enable-coverage` into `coverage_flags`.
  - Set `GATHER_STATISTICS`.
- Lines 8295-8755 configure miscellaneous GCC features:
  - Multilib and multiarch defaults and `ENABLE_MULTIARCH`.
  - Stack clash guard size bounds and `DEFAULT_STK_CLASH_GUARD_SIZE`.
  - `DEFAULT_MATCHPD_PARTITIONS` and `DEFAULT_INSNEMIT_PARTITIONS`.
  - Decimal floating-point support and BID/DPD format defaults by target.
  - Fixed-point support defaults by target.
  - Thread/TLS option validation.
  - Vtable verification, analyzer, Objective-C GC, DWARF2, shared libgcc, gcov, specs string, package version, bug URL, documentation URL, changes URL, language list sanity, Ada install hook, accelerator/offload target metadata, multilib list/generator, and picolibc option capture.
- Lines 8756-9073 start "Checks for other programs":
  - Check whether `make` sets `$(MAKE)`.
  - Locate `awk` and fail if missing.
  - Discover `LN_S`, `LN`, host-prefixed/unprefixed `ranlib`, and install program.
  - Probe `cmp` skip support to select `make_compare_target`.
  - Locate `mktemp`.
  - Locate and version-check `makeinfo`; set `BUILD_INFO`, `MAKEINFO_TOC_INLINE_FLAG`, and warning state.
  - Check recent `Pod::Man` via Perl.
  - Set `MISSING`, locate or wrap `flex` and `bison`.
  - Begin locating and version-checking `python3`; this chunk stops before the resulting `HAVE_PYTHON` assignment block completes.

## State and Outputs

- Persistent generated files in this chunk:
  - `config.log` is opened and populated with platform data, compiler probe details, cache variables, output variables, file substitutions, and `confdefs.h` at exit.
  - `confdefs.h` is created and appended with preprocessor definitions that later become `auto-host.h`.
  - Temporary `conftest*`, `conf$$*`, and small probe files are created and removed repeatedly.
- Major substitution/output variables assigned in this chunk include `SHELL`, `srcdir`, `build`, `host`, `target`, triplet components, `build_subdir`, `build_libsubdir`, `host_subdir`, `target_subdir`, `program_transform_name`, `SYSROOT_CFLAGS_FOR_TARGET`, `TARGET_SYSTEM_ROOT`, `TARGET_SYSTEM_ROOT_DEFINE`, `CROSS_SYSTEM_HEADER_DIR`, `gcc_gxx_include_dir`, `gcc_gxx_libcxx_include_dir`, `GENINSRC`, `CC`, `CFLAGS`, `CXX`, `CXXFLAGS`, `EXEEXT`, `OBJEXT`, `GCC`, `GXX`, `GNATBIND`, `GNATMAKE`, `GDC`, `PICFLAG_FOR_TARGET`, `CXXCPP`, `CPP`, `GREP`, `EGREP`, warning flag sets, checking flags, `coverage_flags`, `enable_multilib`, `enable_multiarch`, `enable_decimal_float`, `enable_fixed_point`, `enable_threads`, `enable_tls`, `enable_shared`, `enable_gcov`, `PKGVERSION`, report/documentation URL variables, offload metadata, `SET_MAKE`, `AWK`, `LN_S`, `LN`, `RANLIB`, `INSTALL`, `BUILD_INFO`, `FLEX`, `BISON`, and partially `PYTHON`.
- Important `confdefs.h` defines emitted in this chunk include package macros, `ENABLE_STDLIB_OPTION`, `DEFAULT_LINKER`/`DEFAULT_DSYMUTIL`/`DEFAULT_ASSEMBLER`/`DEFAULT_WINDRES` when specified, standard header and feature-test macros, size/type macros, `INT64_T_IS_LONG`, `HAVE_SWAP_IN_UTILITY`, `CHECKING_P`, many `ENABLE_*_CHECKING` macros, valgrind macros, `GATHER_STATISTICS`, `ENABLE_MULTIARCH`, `DEFAULT_STK_CLASH_GUARD_SIZE`, `ENABLE_DECIMAL_FLOAT`, `ENABLE_DECIMAL_BID_FORMAT`, `ENABLE_FIXED_POINT`, `ENABLE_VTABLE_VERIFY`, `ENABLE_ANALYZER`, documentation URL defines, `ACCEL_COMPILER`, `OFFLOAD_TARGETS`, `ENABLE_OFFLOADING`, and `OFFLOAD_DEFAULTED`.

## Dependencies

- Shell and core utilities: POSIX-ish shell, `sed`, `expr`, `basename`, `dirname`, `mkdir`, `rm`, `ln`, `cp`, `chmod`, `hostname`/`uname`, `sort`, `diff`, `grep`, `cat`, `mv`, `pwd`.
- GCC source-tree files/scripts: `tree.cc` for source validation, `BASE-VER`, `DEV-PHASE`, `config.in`, aux scripts under `$srcdir`, `$srcdir/..`, or `$srcdir/../..` (`install-sh`, `install.sh`, `shtool`, `config.guess`, `config.sub`, `missing`), and language include paths such as `ada/libgnat` and `d`.
- Host tools: C compiler, C++ compiler, optional Ada tools (`gnatbind`, `gnatmake`), optional D compiler (`gdc`), GNU-compatible or sufficiently capable `grep`/`egrep`, `make`, `awk`, `ranlib`, install utility, `cmp`, `mktemp`, `makeinfo`, `perl` with `Pod::Man`, `flex`, `bison`, and `python3`.
- Optional libraries/headers/tools: valgrind executable and `valgrind/memcheck.h`, system headers, C/C++ standard library headers, linker/assembler/dsymutil/windres paths passed by user.
- Cross-chunk variables referenced but not defined in this line range likely come from the top-level configure environment or later generated script context: `enable_libada`, `enable_as_accelerator_for`, `enable_offload_targets`, `enable_offload_defaulted`, `offload_targets`, `enable_version_specific_runtime_libs`, `target_alias`, `CFLAGS_FOR_TARGET`, and later consumers of the many substitution variables.

## Risks and Edge Cases

- The file is generated Autoconf shell. Manual edits here are high-risk because many sections are mechanically generated from `configure.ac` and M4 macros; changes may be lost or desynchronized from source macros.
- Option parsing accepts abbreviated standard options but only registered package options avoid warnings/errors. Adding options requires updating the Autoconf input, not just the parser output.
- Cache reuse is intentionally strict for precious variables. Changing `CC`, `CXX`, flags, GMP/ISL variables, etc. between runs can abort configure and require cache cleanup.
- Quoting and path handling are fragile around unusual source/build directory names, shell metacharacters, spaces, and old shells. The script has extensive defensive code, but variables such as user-provided tool paths and URLs are inserted into generated shell/C definitions.
- The `LIBRARY_PATH` and `GCC_EXEC_PREFIX` current-directory checks are hard errors. Builds launched from contaminated environments fail early.
- Cross-compilation affects runtime probes. Some checks use compile-time binary search or skip runtime execution, but others rely on cached results or conservative defaults; incorrect `--host`/`--build` use can change behavior.
- Tool detection can silently fall back to wrappers under `$ac_aux_dir/missing` for documentation/generator tools, meaning configure may succeed while later generated artifacts are skipped or stale.
- Warning option probes rely on compilers rejecting unsupported positive forms. GCC's intentional acceptance of unknown `-Wno-*` options is handled by probing the positive option, but non-GCC behavior can still differ.
- `--enable-checking` category parsing is order-sensitive: aggregate categories such as `yes`, `no`, `all`, and `release` reset many individual flags before later category tokens can override them.
- Target-specific defaults for PIC, decimal float, fixed point, gcov, multiarch, sysroot, offload, and libc++ headers encode policy that depends on later target configuration chunks; local changes can have broad build-system effects.
- The line range ends mid-program-check. The Python 3 result and any subsequent program checks must be read in the next chunk before drawing conclusions about final documentation/tool availability.

## Unresolved Cross-Chunk References

- The Python 3 check continues after line 9073. This chunk includes the version classification but not the final complete `HAVE_PYTHON` block or subsequent program checks.
- Later chunks must show how all substitution variables are consumed by `config.status`, Makefile generation, `auto-host.h`, language make fragments, and target-specific configuration files.
- This chunk sets many feature macros in `confdefs.h`, but the final emitted header and generated files are outside the current range.
- Variables for offloading and accelerator mode are referenced here but appear to be supplied by top-level configure or earlier/later generated context not present in this chunk.
- Libtool, linker plugin, GMP/ISL, zlib/zstd, NLS, target CPU defaults, language-specific file lists, and many `ac_subst_vars` advertised early in the file are not configured within this chunk.


### chunk_b1c5d19ef622_0002 lines 9074-18484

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


### chunk_5c032ff1dbd3_0003 lines 18485-26683

# Chunk Research: chunk_5c032ff1dbd3_0003

Source path: `sources/gcc/gcc/configure`  
Line range: 18485-26683

## Scope and Purpose

This chunk is generated Autoconf/libtool shell logic for GCC's `configure` script. It starts inside the libtool setup phase, configures C and C++ libtool tags, discovers host linker and dynamic-loader behavior, emits several configuration defines, then transitions into GCC-specific target tool discovery and assembler/linker feature probes.

The chunk is not a collection of reusable shell functions. Its API surface is the set of configure options it consumes, cache variables it reads/writes, generated files it schedules, and `confdefs.h` preprocessor definitions it appends for later generated headers and Makefiles.

## Configure Inputs and Visible APIs

- Consumes libtool-related configure options:
  - `--enable-static` controls `enable_static`, including package-list handling against `${PACKAGE-default}`.
  - `--with-pic` sets `pic_mode`, defaulting to `default`.
  - `--enable-fast-install` sets `enable_fast_install`, also with package-list handling.
  - `--with-gnu-ld` is parsed again during the C++ tag setup and affects `with_gnu_ld`.
  - `--enable-darwin-at-rpath` is handled in both C and C++ Darwin linker branches, with deployment-target gating.
- Consumes GCC/toolchain options:
  - `--with-darwin-extra-rpath` sets `DARWIN_ADD_RPATH` and `DARWIN_DO_EXTRA_RPATH`, then emits both as defines.
  - `--enable-ld`, `--enable-gold`, and `--with-plugin-ld` influence target linker selection and plugin linker naming.
  - `--enable-gnu-indirect-function` validates `yes` or `no`, defaults from `default_gnu_indirect_function`, and can be forced to `yes` by a RISC-V linker relocation probe.
- Uses Autoconf cache variables extensively, including `lt_cv_objdir`, `lt_cv_path_MAGIC_CMD`, `lt_cv_prog_compiler_*`, `lt_cv_archive_cmds_need_lc`, `lt_cv_dlopen*`, `ac_cv_prog_CXXCPP`, `lt_cv_path_LD`, `lt_cv_prog_gnu_ld`, `gcc_cv_as`, `gcc_cv_ld`, `gcc_cv_nm`, `gcc_cv_objdump`, `gcc_cv_readelf`, `gcc_cv_otool`, `gcc_cv_dsymutil`, and `gcc_cv_as_*`.
- Appends configuration defines visible in this range:
  - `LT_OBJDIR`
  - `DARWIN_DO_EXTRA_RPATH`
  - `DARWIN_ADD_RPATH`
  - `DEFAULT_ASSEMBLER`
  - `DEFAULT_LINKER`
  - assembler feature defines such as `HAVE_GAS_BALIGN_AND_P2ALIGN`, `HAVE_GAS_MAX_SKIP_P2ALIGN`, `HAVE_GAS_LITERAL16`, `HAVE_GAS_SUBSECTION_ORDERING`, `HAVE_GAS_WEAK`, `HAVE_GAS_WEAKREF`, `HAVE_GAS_NSUBSPA_COMDAT`, `HAVE_GAS_BASE64`, and `HAVE_GAS_CV_UCOMP`.
- Schedules generated wrapper/config files through `ac_config_files`, including `as:exec-tool.in`, `collect-ld:exec-tool.in`, and `dsymutil:exec-tool.in` when selected tools are not local in-tree executables.

## Control Flow

- Lines 18485-18639 finish early libtool option/default setup, create or detect the libtool object directory (`.libs` or `_libs`), export `LT_OBJDIR`, and initialize core libtool variables such as `LIBTOOL_DEPS`, `LIBTOOL`, `ofile=libtool`, `can_build_shared=yes`, and `libext=a`.
- Lines 18645-18823 handle platform-specific early state and `file`/`MAGIC_CMD` discovery when `deplibs_check_method` needs file-magic checks. The search honors `ac_tool_prefix`, `PATH`, `/usr/bin`, and `MAGIC_CMD` overrides.
- Lines 18829-20688 configure the default C libtool tag:
  - Sets C test commands and simple test bodies.
  - Records compiler/linker boilerplate diagnostics so later feature probes can distinguish real warnings from normal compiler noise.
  - Determines compiler flags for no-builtin behavior, PIC generation, static linking, `-c -o`, and parallel build locking.
  - Builds a large `case $host_os` matrix for C shared-library linker support, archive commands, symbol-export commands, hardcoding rules, runtime-path behavior, and platform-specific warnings.
  - Tests whether archive commands need explicit `-lc`.
- Lines 20854-21684 compute C dynamic linker characteristics and hardcode policy. This includes GCC search path extraction, host-specific library name patterns, shared-library suffixes, `shlibpath_var`, `sys_lib_search_path_spec`, `sys_lib_dlsearch_path_spec`, `dynamic_linker`, and the final `hardcode_action`. If hardcoding requires relinking or inherited rpaths, `enable_fast_install` is disabled; if shared libraries are off or shlibpath overrides runpath, fast install may be marked needless.
- Lines 21699-22292 handle `dlopen` support, library stripping, and final C shared/static build decisions. `dlopen` detection uses platform defaults, function checks, library checks (`-ldl`, `-ldld`, `-lsvld`), and optional runtime tests for programs that `dlopen` themselves. AIX may force static libraries off when shared libraries occupy the same namespace.
- Lines 22293-24573 switch to the C++ libtool tag:
  - Validates the C++ preprocessor when a usable `CXX` is present.
  - Initializes `_CXX` variants of archive, hardcode, export, and compiler flag variables.
  - Re-discovers the linker for the C++ context and determines GNU ld status.
  - Repeats the platform-specific shared-library matrix for C++, including compiler-specific branches for G++, AIX, Darwin, HP-UX, IRIX, Linux compiler families, OpenBSD, Solaris, and others.
  - Derives C++ predep/postdep objects and library search paths from verbose linker output, then checks PIC/static/`-c -o` support and explicit `-lc` needs.
- Lines 24646-25356 repeat dynamic linker characteristics and hardcode-action computation for the C++ tag. Values are written into C++-specific variables where needed, while some generic variables such as `dynamic_linker`, `shlibpath_var`, and `variables_saved_for_relink` are recalculated in the tag context.
- Lines 25398-25428 emit Darwin rpath configuration defines. `ENABLE_DARWIN_AT_RPATH_TRUE/FALSE` are set for conditional Makefile fragments, while `DARWIN_DO_EXTRA_RPATH` and `DARWIN_ADD_RPATH` are written to `confdefs.h`.
- Lines 25433-25853 identify the target assembler and linker to use for feature probing:
  - Prefer explicit defaults (`DEFAULT_ASSEMBLER`, `DEFAULT_LINKER`), then in-tree `gas`/`ld`, local executables, target tool variables, and finally `PATH` lookup.
  - Special-case Solaris assembler/linker detection and emit `DEFAULT_ASSEMBLER`/`DEFAULT_LINKER` boolean-style defines.
  - Track `ORIGINAL_AS_FOR_TARGET`, `ORIGINAL_PLUGIN_LD_FOR_TARGET`, and `ORIGINAL_LD_FOR_TARGET`.
  - Detect whether the linker is GNU ld, gold, mold, or Wild, and probe an alternate `.gold` linker for split-stack support when gold is not the default.
- Lines 25858-26202 discover target `nm`, `objdump`, `readelf`, `otool`, and `dsymutil`, preferring in-tree or just-built tools before falling back to configured tool variables and `PATH`. It preserves `ORIGINAL_NM_FOR_TARGET` and `ORIGINAL_DSYMUTIL_FOR_TARGET`, and may add `dsymutil:exec-tool.in` to `ac_config_files`.
- Lines 26210-26683 compute assembler flags and probe assembler features. The target-driven flags include Darwin `-arch`, Solaris `-m32/-m64`, generic ELF `--32/--64/--x32`, and AMDGCN object/triple flags. Individual probes assemble short snippets and append feature defines when successful. The chunk ends after computing `gif` and beginning a `confdefs.h` append for the GNU indirect function setting.

## State and Data Dependencies

- Mutates global configure state for later chunks:
  - `enable_static`, `enable_shared`, `enable_fast_install`, `pic_mode`, `can_build_shared`, `need_locks`, `libext`, `shrext_cmds`, `dynamic_linker`, `variables_saved_for_relink`, and many `lt_prog_*` variables.
  - C++ tag variants such as `archive_cmds_CXX`, `archive_expsym_cmds_CXX`, `lt_prog_compiler_pic_CXX`, `lt_prog_compiler_static_CXX`, `hardcode_action_CXX`, and `with_gnu_ld_CXX`.
  - GCC tool variables such as `gcc_cv_as`, `gcc_cv_ld`, `gcc_cv_nm`, `gcc_cv_objdump`, `gcc_cv_readelf`, `gcc_cv_otool`, `gcc_cv_dsymutil`, `gas`, `gnu_ld`, `ld_is_gold`, `ld_is_mold`, and `ld_is_wild`.
- Writes temporary probe files (`conftest.*`, `conftest.s`, `conftest.o`, `conftest.err`, `conftest.exp`, `conftest.er2`, directories such as `conftest/out`) and generally removes them after each probe.
- Temporarily mutates `LIBS`, `LDFLAGS`, `CPPFLAGS`, `CC`, `ac_ext`, `ac_compile`, `ac_link`, `IFS`, and `libdir`, then restores them around probes where required.
- Depends on Autoconf helper functions and variables defined outside this chunk, including `ac_fn_c_try_link`, `ac_fn_cxx_try_link`, `ac_fn_c_check_func`, `ac_fn_cxx_try_cpp`, `as_fn_error`, `as_fn_executable_p`, `$as_echo`, `$GREP`, `$EGREP`, `$SED`, `$AWK`/`awk`, `$RM`, `$NM`, `$LD`, `$OBJDUMP`, `$PATH_SEPARATOR`, and compiler/linker configuration discovered in earlier chunks.

## External Commands and Platform Dependencies

- Uses compiler and linker commands directly: `$CC`, `$CXX`, `$LD`, `gcc -print-prog-name=ld`, `$CC -print-search-dirs`, `$CC -print-multi-os-directory`, `$CC -V`, `$LD -v`, `$LD --help`, and platform-specific commands such as `dump`, `strings`, `ldconfig`, and `otool`/`dsymutil` selection.
- Uses binutils-like tools: assembler (`gcc_cv_as`), linker (`gcc_cv_ld`), `nm`, `objdump`, `readelf`, `strip`, `ar`, and `ranlib`.
- Reads host files in limited probes, such as `/etc/ld.so.conf`, `/usr/bin/objformat`, `/usr/libexec/ld.so`, and Solaris `/usr/ccs/bin/as` or `/usr/ccs/bin/ld`.
- Contains platform matrices for AIX, AmigaOS, BeOS, Cygwin/MinGW/pw32/cegcc, Darwin/rhapsody, FreeBSD/DragonFly, Haiku, HP-UX, Interix, IRIX, Linux/kBSD/kOpenSolaris/GNU/uClinux, NetBSD, OpenBSD, OS/2, OSF, Solaris, SunOS, SYSV variants, VxWorks, QNX, and others.

## Risks and Fragile Areas

- This chunk is generated shell code with extensive shared global state. Small ordering changes can corrupt later libtool tag generation because comments explicitly warn that the macros lack encapsulation and depend on sequence.
- Many probe commands are assembled through `eval` and variable substitution. Incorrect quoting in `archive_cmds`, `hardcode_libdir_flag_spec`, `whole_archive_flag_spec`, or path variables can change configure behavior or run malformed shell.
- Cross-compilation has inherent uncertainty. Runtime probes such as self-`dlopen` return `cross` rather than definitive `yes/no`, and comments state that build-to-target tools are assumed to resemble host-to-target tools when `build != host`.
- Host/tool detection can be affected by `PATH`, user-provided tool variables, in-tree tool presence, and cached values. A stale cache can bypass a probe and feed incorrect linker or assembler capabilities into generated GCC configuration.
- Platform-specific fallbacks deliberately disable shared libraries on some unsupported or risky combinations. Accidental changes to these cases can silently alter whether GCC builds shared support.
- The C and C++ libtool tag sections duplicate similar logic but with different variable names. A one-sided edit can desynchronize C and C++ behavior.
- The chunk ends mid-write of the `GNU_INDIRECT_FUNCTION` define. Any per-file merge must include the next chunk to know the exact macro name/value emitted after the open `cat >>confdefs.h`.

## Unresolved Cross-Chunk References

- The line range starts mid-configure flow. Inputs such as `enable_shared`, `enable_dlopen`, `ltmain`, `lt_cv_prog_gnu_ld`, `deplibs_check_method`, `file_magic_cmd`, `file_magic_test_file`, compiler variables, target triplets, and Autoconf helper definitions are established in earlier chunks.
- The C and C++ libtool state produced here is likely consumed later when the script writes the final `libtool` file and substitutes Makefile variables; that emission is outside this line range.
- `ac_config_files` additions for tool wrappers are only queued here. The actual generation of those files happens later in Autoconf output logic.
- Tool variables discovered here (`ORIGINAL_AS_FOR_TARGET`, `ORIGINAL_LD_FOR_TARGET`, `ORIGINAL_NM_FOR_TARGET`, `ORIGINAL_DSYMUTIL_FOR_TARGET`, `ld_is_gold`, `ld_is_mold`, `ld_is_wild`, assembler feature defines) are used by later GCC configure checks and generated headers outside this chunk.
- The `gif` variable and the open `confdefs.h` append at line 26683 require the following chunk to resolve the final `GNU_INDIRECT_FUNCTION` define and any downstream ifunc handling.


### chunk_cfc89eb8985b_0004 lines 26684-35179

# Chunk Research: chunk_cfc89eb8985b_0004

Source path: `sources/gcc/gcc/configure`
Line range: 26684-35179

## Scope Overview

This chunk is a late, generated-autoconf section of GCC's `configure` script. It starts at the tail of the previous GNU indirect-function probe, then performs a large sequence of host, target, assembler, linker, C library, language, plugin, PIE, CET, and target ABI feature checks. Most work is done by shell conditionals, `case` dispatch over `target`, `target_os`, `host`, and `cpu_type`, generated `conftest` source/assembly snippets, and Autoconf helper functions such as `ac_fn_cxx_try_compile`, `ac_fn_cxx_try_link`, `ac_fn_cxx_try_run`, `ac_fn_cxx_try_cpp`, and `ac_fn_cxx_check_func`.

The chunk's main outputs are cache variables (`gcc_cv_*`, `ac_cv_*`), generated preprocessor definitions appended to `confdefs.h`, generated build helper files (`Make-hooks`, `option-includes.mk`, `.gdbinit`, `gcc-driver-name.h`), and make/configuration substitution variables such as `PICFLAG`, `LD_PICFLAG`, `pluginlibs`, `LIBGDIAGNOSTICS`, `LINKER_HASH_STYLE`, `DIAGNOSTICS_*_DEFAULT`, `libgccjit_version`, `CET_HOST_FLAGS`, and language-fragment lists.

The line range ends in the middle of the `s390*-linux*` `--enable-s390-excess-float-precision` autodetection test, so the final result handling for that option is a cross-chunk continuation.

## APIs and Entry Points

This is shell script, so "APIs" are configure options, generated macros, cache variables, and build variables rather than C/C++ functions.

### Linker Version and Visibility

- Parses `$gcc_cv_ld --version` or Solaris `$gcc_cv_ld -V` into `ld_ver`, `ld_vers`, `ld_date`, `ld_vers_major`, `ld_vers_minor`, and `ld_vers_patch`.
- Enforces GNU ld 2.30+ on Solaris targets when GNU ld is used.
- Checks linker `.hidden` support into `gcc_cv_ld_hidden`.
  - In-tree GNU ld is accepted for ELF binutils 2.13+.
  - gold, mold, and wild are assumed to support it.
  - old GNU ld versions and unknown non-GNU targets are rejected except AIX, Darwin, HP-UX, and Solaris cases.
- Combines previous assembler hidden support (`gcc_cv_as_hidden`) with linker support to set `libgcc_visibility=yes` and define `HAVE_GAS_HIDDEN`.
- Checks read-only/read-write section mixing with assembler/linker/objdump test objects and defines `HAVE_LD_RO_RW_SECTION_MIXING` when the resulting section is writable.

### Init/Fini Arrays and Host Aliases

- Handles `--enable-initfini-array`.
  - Native IA-64 runs a program using `.init_array`.
  - Other native ELF targets test linker sorting of `.ctors`, `.dtors`, `.init_array.N`, and `.fini_array.N`, including Solaris assembler/linker syntax variants.
  - A C preprocessor test requires ELF plus glibc 2.4+ or Solaris support.
  - Cross AArch64 Linux is assumed supported; most other cross configurations default to no.
  - Defines `HAVE_INITFINI_ARRAY_SUPPORT` as `1` or `0`.
- Checks host/build C++ support for `__attribute__((alias))` and defines `HAVE_ATTRIBUTE_ALIAS`.

### Generic Assembler Capabilities

- LoongArch-only check for assembler `-mno-relax`, used to disable relaxation during LEB128 probing.
- Checks `.uleb128` and `.sleb128` plus symbol arithmetic by assembling a `.data` sequence and verifying bytes with `objdump`, `otool`, or `readelf`; defines `HAVE_AS_LEB128` to `1` or `0`.
- Defines helper shell function `gcc_fn_eh_frame_ro()` to assemble `conftest.s` with an optional mode flag and inspect `.eh_frame` read-only status.
- Checks CFI support:
  - `.cfi_startproc`, `.cfi_offset`, `.cfi_same_value`, `.cfi_def_cfa`, `.cfi_escape`, `.cfi_endproc`.
  - Solaris additionally verifies `.eh_frame` read/write expectations against `gcc_cv_ld_ro_rw_mix`, `as_32_opt`, and `as_64_opt`.
  - Darwin x86/powerpc disables CFI despite assembler acceptance because of compact-unwind incompatibilities.
  - Defines `HAVE_GAS_CFI_DIRECTIVE`.
- If CFI and objdump are available, checks long CFI advances and defines `HAVE_GAS_CFI_WORKING`.
- Checks `.cfi_personality` and defines `HAVE_GAS_CFI_PERSONALITY_DIRECTIVE`.
- Checks `.cfi_sections .debug_frame`, with PE/COFF relocation validation, and defines `HAVE_GAS_CFI_SECTIONS_DIRECTIVE`.
- Checks old GAS `.eh_frame` optimization bug by comparing expected object dumps; defines `USE_AS_TRADITIONAL_FORMAT` if `--traditional-format` is needed.
- Checks section flags and formats:
  - Exclude flag `"e"` or Solaris `#exclude`, defining `HAVE_GAS_SECTION_EXCLUDE`.
  - `SHF_GNU_RETAIN` `"R"` flag, disabled for Solaris ld, defining `HAVE_GAS_SHF_GNU_RETAIN`.
  - Link-order `"o"` flag, disabled for Solaris ld, defining `HAVE_GAS_SECTION_LINK_ORDER`.
  - Mergeable string sections with `@progbits` or `%progbits`, defining `HAVE_GAS_SHF_MERGE`.
  - COMDAT group syntax for GNU as, `%progbits`, or Solaris `.group`, gated by linker support and `--enable-comdat`, defining `HAVE_COMDAT_GROUP`.
- Checks DWARF line table `.loc ... is_stmt` and `discriminator` support, defining `HAVE_GAS_LOC_STMT` and `HAVE_GAS_DISCRIMINATOR`.
- Captures `--enable-newlib-nano-formatted-io` as a validated yes/no flag for later GCC feature gating.

### TLS Probing

- Builds an architecture-specific TLS assembly snippet in `conftest_s` and optional assembler flags in `tls_as_opt`.
- Covers many targets: Alpha, ARC, CRIS, FR-V, HPPA Linux, ARM, i386/x86_64, IA-64, LoongArch, MicroBlaze, MIPS, m68k, AArch64, OpenRISC, PowerPC AIX/ELF, RISC-V, s390/s390x, SH, SPARC, and Xtensa.
- Honors `--enable-tls`:
  - `no` disables.
  - `yes` forces `HAVE_AS_TLS`.
  - default probes when a target snippet exists.
- For Windows/PE/Cygwin/MinGW targets, validates that linker handling of `@secrel32` relocations is not broken; it errors if support cannot be verified or the linker is known broken.
- Defines `HAVE_AS_TLS` when enabled or detected.

### Target-Specific Linker/Assembler Checks

- Checks linker `-Bstatic`/`-Bdynamic` or target equivalents (`-bstatic`/`-bdynamic` on AIX, `-aarchive_shared`/`-adefault` on HP-UX), defining `HAVE_LD_STATIC_DYNAMIC`, `LD_STATIC_OPTION`, and `LD_DYNAMIC_OPTION`.
- Checks version-script support and records `ld_version_script_option` for JIT makefiles, using `--version-script` for GNU/in-tree ld or `-M` for Solaris.
- Checks linker soname option and records `ld_soname_option` (`-soname`, Darwin `-install_name`, Solaris `-h`) for JIT makefiles.
- Optionally checks GNU ld `--demangle` and defines `HAVE_LD_DEMANGLE`.
- Checks LTO linker plugin support from `liblto_plugin.la`, `ORIGINAL_PLUGIN_LD_FOR_TARGET`, GNU ld/gold versions, and mold. Defines numeric `HAVE_LTO_PLUGIN`:
  - `0` no plugin support.
  - `1` old gold support only when explicitly requested via `-fuse-linker-plugin`.
  - `2` default-capable support.
- Darwin assembler checks for `-mmacosx-version-min` and `.build_version`, defining `HAVE_AS_MMACOSX_VERSION_MIN_OPTION` and `HAVE_AS_MACOS_BUILD_VERSION`.
- CPU/target checks define many target macros, including:
  - AArch64: `HAVE_AS_MABI_OPTION`, `HAVE_AS_SMALL_PIC_RELOCS`, `HAVE_AS_AEABI_BUILD_ATTRIBUTES`, plus validation of branch-protection and Cortex-A53 workaround configure options.
  - Alpha: explicit and `jsrdirect` relocation support.
  - AVR: `--mlink-relax`, `-mrmw`, `-mgcc-isr`, avrxmega `.rodata` in flash, and avrxmega2/4 FLMAP linker support.
  - CRIS: `-no-mul-bug-abort`.
  - SPARC: `-relax`, offsetable `%lo()`, LEON instructions.
  - x86/PE and x86 ELF: Cygwin wrapper capability, `.comm` alignment, `.secrel32`, section alignment, LLVM assembler `x86-pad-for-align`, x87 mnemonics, cmov syntax, `.quad`, `sahf`, movq syntax, HLE prefixes, swap suffix, different-section deltas, rep/lock prefixes, `ud2`, multiple TLS relocations, GOT32X, code-6 GOTTPREL, GOTOFF in data, and `___tls_get_addr` via GOT.
  - IA-64: `ltoffx`/`ldxmov` relocations.
  - PowerPC/AIX/ELF: `.machine`, `mfcr` fields, Power10 HTM, rel16, VSX, `.gnu_attribute`, entry markers, PLT sequence markers, AIX `.ref`, and AIX DWARF location list support.
  - MIPS: pcrel and gp-rel explicit relocs, `-mno-shared`, `.gnu_attribute`, `.module`, `.micromips`, `.dtprelword`, DSPR1, explicit JALR relocation, linker `.eh_frame` personality relaxation, and `-mnan=`.
  - MSP430: `.gnu_attribute` and `.mspabi_attribute`.
  - NDS32: `.attribute`.
  - RISC-V: `-misa-spec=`, several `-march` extension spellings, and B extension support.
  - LoongArch: `.dtprelword`, explicit relocs, call36, EH frame pcrel encoding, `-mrelax`, conditional branch relaxation, TLS LE relaxation, and 16-byte atomics.
  - s390: `.gnu_attribute`, `.machine`/`.machinemode`, architecture modifiers, vector load/store alignment hints, and z13-specific alignment hints.
- Requires GNU assembler for MIPS, LoongArch, and HP-UX unless cross/build conditions make direct verification impossible.
- Requires LLVM assembler version 13.0.1+ for AMD GCN.
- Checks ARM assembler context-specific architecture extensions and defines `HAVE_GAS_ARM_EXTENDED_ARCH`.

### DWARF and Debug Section Checks

- Selects a target-specific `insn` for assembler DWARF tests based on `cpu_type`.
- Checks DWARF2 `.debug_line` emission and a duplicate `.file` bug; defines `HAVE_AS_DWARF2_DEBUG_LINE` only when both pass.
- If LEB128 is supported, checks DWARF2 debug view support and defines `HAVE_AS_DWARF2_DEBUG_VIEW`.
- Checks assembler `--gdwarf2` and `--gdwarf-5` support, defining `HAVE_AS_GDWARF2_DEBUG_FLAG` and `HAVE_AS_GDWARF_5_DEBUG_FLAG`.
- Assembles synthetic compiler-generated DWARF4 `.debug_line` for 64-bit then 32-bit address sizes, verifies `--gdwarf-4`, APP marker handling, and whether `--gdwarf-4`/`--gdwarf-5` works for all sources without causing `conftest.s` to appear as a compile unit. Defines `HAVE_AS_WORKING_DWARF_N_FLAG`.
- Checks assembler `--debug-prefix-map` and defines `HAVE_AS_DEBUG_PREFIX_MAP`.
- Checks assembler compressed debug support:
  - `0` unsupported.
  - `1` zlib supported.
  - `2` zstd also supported.
  - Defines `HAVE_AS_COMPRESS_DEBUG`, `AS_COMPRESS_DEBUG_OPTION`, and `AS_NO_COMPRESS_DEBUG_OPTION`.
- Checks `.lcomm` alignment and defines `HAVE_GAS_LCOMM_WITH_ALIGNMENT`.

### Target C Library and Linker Runtime Features

- Defines `PREFIX_INCLUDE_DIR` for non-system native installs without sysroot.
- Determines target glibc version from `--with-glibc-version` or `$target_header_dir/features.h`, defining `TARGET_GLIBC_MAJOR` and `TARGET_GLIBC_MINOR`.
- Handles `--enable-gnu-unique-object`; when not explicit, requires assembler `gnu_unique_object` plus glibc 2.11+ before defining `HAVE_GAS_GNU_UNIQUE_OBJECT`.
- Checks assembler tolerance for `# 0 ""` line directives and defines `HAVE_AS_LINE_ZERO`.
- Checks thin archive support with GNU ar `rcT`.
- Checks linker support for:
  - `--eh-frame-hdr`, defining `HAVE_LD_EH_FRAME_HDR`.
  - PIE, defining `HAVE_LD_PIE`.
  - PIE copy relocations, defining `HAVE_LD_PIE_COPYRELOC`.
  - EH-compatible `--gc-sections`, defining `HAVE_LD_EH_GC_SECTIONS`.
  - known EH GC bug, defining `HAVE_LD_EH_GC_SECTIONS_BUG`.
  - compressed debug sections, defining `HAVE_LD_COMPRESS_DEBUG` and `LD_COMPRESS_DEBUG_OPTION`.
  - Solaris `-z ctf`, defining `HAVE_LD_CTF`.
  - Darwin ld64 capabilities (`LD64_VERSION`, `LD64_HAS_DEMANGLE`, `LD64_HAS_EXPORT_DYNAMIC`, `LD64_HAS_NO_DEDUPLICATE`, `LD64_HAS_PLATFORM_VERSION`, `LD64_HAS_MACOS_VERSION_MIN`) and dsymutil version macros.
  - PE broken DWARF5 and `--disable-dynamicbase`, defining `HAVE_LD_BROKEN_PE_DWARF5` and `HAVE_LD_PE_DISABLE_DYNAMICBASE`.
  - `--as-needed`/`--no-as-needed`, defining `HAVE_LD_AS_NEEDED`, `LD_AS_NEEDED_OPTION`, `LD_NO_AS_NEEDED_OPTION`, and optionally `USE_LD_AS_NEEDED_LDSCRIPT`.
  - Solaris clearcap mapfiles, defining `HAVE_LD_CLEARCAP`.
  - PowerPC `.gnu.attributes` long-double merging, no-dot-symbols, large TOC, and TOC pointer alignment, defining corresponding macros.
  - `--build-id`, defining `HAVE_LD_BUILDID`; `--enable-linker-build-id` can define `ENABLE_LD_BUILDID`.
  - `--sysroot`, defining `HAVE_LD_SYSROOT`.
- Handles `--enable-libssp` and checks whether target libc provides stack protector support, defining `TARGET_LIBC_PROVIDES_SSP`.
- Handles `--enable-default-ssp`, defining `ENABLE_DEFAULT_SSP` only when target libc support exists and target is not IA-64.
- Defines `TARGET_PROVIDES_LIBATOMIC` if `TARGET_CONFIGDIRS` includes `libatomic`.
- Checks target `<sys/sdt.h>` and defines `HAVE_SYS_SDT_H`.
- Determines default 128-bit long double support for PowerPC, SPARC, s390, and Alpha Linux targets, defining `TARGET_DEFAULT_LONG_DOUBLE_128`.
- Validates `--with-long-double-format` for 64-bit PowerPC VSX Linux only.
- Checks PowerPC glibc 2.23+ HWCAP-in-TCB support and defines `TARGET_LIBC_PROVIDES_HWCAP_IN_TCB`.
- Checks MIPS libc PT_GNU_STACK handling and defines `TARGET_LIBC_GNUSTACK`.
- Checks target `dl_iterate_phdr` support for Solaris, DragonFly/FreeBSD headers, and musl Linux, defining `TARGET_DL_ITERATE_PHDR`.

### Build-System, Language, and Plugin Outputs

- Rejects obsolete `--with-gc`.
- Captures `HOST_LIBS`.
- Handles `--with-system-zlib`, controlling `zlibdir` and `zlibinc`.
- Handles maintainer mode and tool defaults (`MAINT`, `CTAGS`, `ETAGS`, `CSCOPE`).
- Handles deprecated `--enable-link-mutex` and current `--enable-link-serialization`, setting `DO_LINK_MUTEX` and `DO_LINK_SERIALIZATION`.
- Scans `${srcdir}/*/config-lang.in`:
  - Reads `language`, `gcc_subdir`, `compilers`, `outputs`, `gtfiles`, `subdir_requires`.
  - Builds `subdirs`, `all_selected_languages`, `all_lang_configurefrags`, `all_lang_makefrags`, `all_languages`, `all_compilers`, `all_outputs`, `all_gtfiles`, `lang_opt_files`, `lang_specs_files`, and `lang_tree_files`.
  - Defines `ENABLE_LTO` when the selected language set includes LTO.
- Builds `check_languages` and `selftest_languages`.
- Generates `Make-hooks` with per-language target dependencies and optional serialized link ordering.
- Generates `option-includes.mk` from `$srcdir/opt-include.awk` and `$all_opt_files`.
- Generates `.gdbinit`, adding source directories, config output file path directory, language subdirectories, `gdbinit.in`, `gdbhooks`, and ASan helper script when `CFLAGS` includes `-fsanitize=address`.
- Sets `gcc_tooldir`.
- Captures `--enable-version-specific-runtime-libs`.
- Emits user-facing link setup messages for native/cross build combinations.
- Defines `HAVE_isl` when `ISLLIBS` is non-empty.
- Handles `--enable-plugin`:
  - Defaults to enabled except MinGW, where default plugin support is disabled.
  - MinGW explicit plugin support uses import-library/export flags and skips normal checks.
  - Darwin uses `nm -g` or target `nm`; other hosts use `objdump -T`.
  - Checks exported symbols and uses `-rdynamic` if needed.
  - Searches for `dlopen` in default libs and `-ldl`.
  - Tests building a shared object with `-fPIC -shared`, or Darwin `-shared -undefined dynamic_lookup`.
  - Fails explicitly requested plugin builds when required host support is missing.
  - Defines `ENABLE_PLUGIN`.
- Handles `--enable-host-shared`, `--enable-host-pie`, `--enable-libgdiagnostics`, `--enable-host-bind-now`, `--enable-libquadmath-support`, `--with-linker-hash-style`, `--with-diagnostics-color`, and `--with-diagnostics-urls`.
- Generates `gcc-driver-name.h` with `GCC_DRIVER_NAME` from `${target_noncanonical}`, GCC base version, and `exeext`.
- Handles `--enable-versioned-jit`, setting `libgccjit_version`.
- Handles `--enable-default-pie` and defines `ENABLE_DEFAULT_PIE`.
- Checks host compiler/linker flags:
  - `-fno-PIE`, setting `gcc_cv_c_no_fpie`.
  - `-no-pie`, setting `gcc_cv_no_pie`.
  - Computes `PICFLAG` from host shared/PIE/no-PIE policy.
  - Computes `LD_PICFLAG`, appending `-Wl,-z,now` for `--enable-host-bind-now`.
- Handles Intel CET host flags:
  - Validates `--enable-cet=yes|no|auto`.
  - Only considers Linux i386/x86_64 hosts.
  - Checks compiler/assembler `-fcf-protection` and `setssbsy`.
  - Checks link support for `-fcf-protection=none -Wl,-z,ibt,-z,shstk`.
  - On native builds, runs probes for multi-byte NOP support and whether host CET is active; errors if CET is disabled on a CET-enabled host.
  - Sets `CET_HOST_FLAGS=-fcf-protection` only if CET is enabled, then clears it unless selected languages include JIT.
- Checks linker `-z bndplt` and `--push-state`/`--pop-state`, defining `HAVE_LD_BNDPLT_SUPPORT` and `HAVE_LD_PUSHPOPSTATE_SUPPORT`.
- Starts s390 Linux `--enable-s390-excess-float-precision` handling and autodetection of whether target libc `float_t` is clamped to `double`.

## Control Flow

The chunk is a linear configure pipeline with several large `case` dispatches:

1. Finish the prior GNU indirect-function macro emission and establish linker version metadata.
2. Run generic linker/assembler feature probes that affect global code generation and libgcc behavior.
3. Run constructor/destructor array and host compiler alias probes.
4. Run broad assembler syntax and object-format capability checks, mostly producing `HAVE_GAS_*` and `HAVE_AS_*` macros.
5. Build one target-specific TLS assembly test and decide whether TLS support is available or forced.
6. Run target OS and CPU-specific checks through nested `case "$target_os"` and `case "$target"` blocks.
7. Run debug-info, compressed-debug, and `.lcomm` capability checks.
8. Determine target libc capabilities from headers, configured glibc version, direct compile/link checks, and target triples.
9. Configure maintainer/link serialization settings and language hook files.
10. Configure plugin, host shared/PIE, diagnostics, JIT versioning, default PIE, CET, and late linker options.
11. Enter the s390 excess-float-precision autodetection block, which continues beyond this chunk.

Most probes follow the same pattern:

- Respect a cached `gcc_cv_*` or `ac_cv_*` variable when available.
- Initialize the result to `no`, `0`, or `unknown`.
- Check that required tools such as `$gcc_cv_as`, `$gcc_cv_ld`, `$gcc_cv_objdump`, `$gcc_cv_nm`, `$AR`, `$CC`, or `$CXX` are available.
- Write a temporary `conftest` source or assembly file.
- Run the tool under test, logging the command through generated Autoconf `ac_try` scaffolding.
- Inspect exit status, output, object dump, symbol table, or executable behavior.
- Remove temporary files.
- Append preprocessor defines to `confdefs.h` or assign build variables.

Error paths are mostly hard failures through `as_fn_error`, used when an explicit user option cannot be honored, a required target tool is too old, or a target-specific safety check cannot be completed.

## State and Outputs

Important mutable state introduced or changed in this chunk includes:

- Linker metadata: `ld_ver`, `ld_vers`, `ld_date`, `ld_vers_major`, `ld_vers_minor`, `ld_vers_patch`, `ld_is_gold`, `ld_bndplt_support`, `ld_pushpopstate_support`.
- Linker cache/state variables: `gcc_cv_ld_hidden`, `gcc_cv_ld_ro_rw_mix`, `gcc_cv_ld_static_dynamic`, `gcc_cv_ld_version_script`, `gcc_cv_ld_soname`, `gcc_cv_ld_demangle`, `gcc_cv_lto_plugin`, `gcc_cv_ld_eh_frame_hdr`, `gcc_cv_ld_pie`, `gcc_cv_ld_pie_copyreloc`, `gcc_cv_ld_eh_gc_sections`, `gcc_cv_ld_eh_gc_sections_bug`, `gcc_cv_ld_compress_debug`, `gcc_cv_ld_ctf`, `gcc_cv_ld_as_needed`, `gcc_cv_ld_buildid`, `gcc_cv_ld_sysroot`.
- Assembler cache variables: `gcc_cv_as_leb128`, `gcc_cv_as_cfi_*`, `gcc_cv_as_eh_frame`, section flag variables, COMDAT variables, TLS variables, target-specific `gcc_cv_as_*` values, DWARF/debug variables, and compressed-debug variables.
- Target libc/ABI variables: `glibc_version_major`, `glibc_version_minor`, `gcc_cv_libc_provides_ssp`, `gcc_cv_target_ldbl128`, `gcc_cv_libc_provides_hwcap_in_tcb`, `gcc_cv_libc_gnustack`, `gcc_cv_target_dl_iterate_phdr`, and partial `enable_s390_excess_float_precision`.
- Host/build variables: `HOST_LIBS`, `zlibdir`, `zlibinc`, `MAINT`, `DO_LINK_MUTEX`, `DO_LINK_SERIALIZATION`, `PICFLAG`, `LD_PICFLAG`, `CET_HOST_FLAGS`, `pluginlibs`, `LIBGDIAGNOSTICS`, `ENABLE_LIBQUADMATH_SUPPORT`, `LINKER_HASH_STYLE`, `DIAGNOSTICS_COLOR_DEFAULT`, `DIAGNOSTICS_URLS_DEFAULT`, `gcc_driver_version`, `libgccjit_version`.
- Language/build-file variables: `subdirs`, `lang_opt_files`, `lang_specs_files`, `lang_tree_files`, `all_languages`, `all_compilers`, `all_outputs`, `all_lang_configurefrags`, `all_lang_makefrags`, `all_gtfiles`, `all_selected_languages`, `check_languages`, `selftest_languages`, `option_includes`.
- Generated files: `Make-hooks`, `option-includes.mk`, `.gdbinit`, and `gcc-driver-name.h`.
- Generated preprocessor macros include many `HAVE_*`, `TARGET_*`, `ENABLE_*`, `LD64_*`, and option string definitions appended to `confdefs.h`.

The script temporarily mutates and restores `CFLAGS`, `CXXFLAGS`, `LDFLAGS`, and `LIBS` around plugin, PIE, CET, and cross-header tests. Those save/restore pairs are important because later configure checks reuse the same shell variables.

## Dependencies

This chunk depends on earlier configure setup for:

- Canonical triplets and target metadata: `build`, `host`, `target`, `target_os`, `cpu_type`, `target_noncanonical`, `target_header_dir`, `tm_file`, `with_cpu`.
- Tool discoveries: `gcc_cv_as`, `gcc_cv_ld`, `gcc_cv_objdump`, `gcc_cv_readelf`, `gcc_cv_otool`, `gcc_cv_nm`, `ac_cv_prog_OBJDUMP`, `AR`, `CC`, `CXX`, `EGREP`, `AWK`, `SED`, `nm`, `dsymutil`, and `get_gcc_base_ver`.
- Toolchain identity flags: `in_tree_ld`, `in_tree_ld_is_elf`, `gcc_cv_gld_major_version`, `gcc_cv_gld_minor_version`, `gnu_ld`, `gas`, `solaris_ld`, `solaris_as`, `ld_is_gold`, `ld_is_mold`, `ld_is_wild`, `ld64_flag`, `dsymutil_flag`, `demangler_in_ld`, `as_32_opt`, `as_64_opt`, `ld_64_opt`, `fw_as_opt`, `target_type_format_char`.
- User/configure options parsed earlier or by this chunk: `enable_tls`, `enable_languages`, `enable_bootstrap`, `with_build_subdir`, `with_sysroot`, `with_headers`, `prefix`, `local_prefix`, `with_abi`, `enable_plugin`, `enable_host_shared`, `enable_host_pie`, `enable_host_bind_now`, and others.
- Source-tree files: language `config-lang.in`, `lang.opt`, `lang-specs.h`, `*-tree.def`, `opt-include.awk`, `BASE-VER`, `gdbinit.in`, `gdbasan.in`, and generated or configured `liblto_plugin.la`.
- Target headers in `$target_header_dir`, especially `features.h`, `bits/wordsize.h`, `bits/uClibc_config.h`, `sys/cdefs.h`, `sys/sdt.h`, and `sys/link_elf.h`.
- Autoconf helper functions/macros generated earlier in the script: `as_fn_error`, `ac_fn_cxx_try_compile`, `ac_fn_cxx_try_link`, `ac_fn_cxx_try_run`, `ac_fn_cxx_try_cpp`, `ac_fn_cxx_check_func`, and `$as_echo`.

## Risks and Edge Cases

- The line range starts in the tail of a previous probe. `HAVE_GNU_INDIRECT_FUNCTION` is emitted here, but the `gif` computation is outside this chunk.
- Generated shell conditionals are sensitive to unset variables. Several numeric comparisons assume parsed version components are non-empty once a given linker family is detected.
- Some probes infer support from `--help` output rather than compiling/linking a real program. This is fast but can mis-detect wrappers or linkers with incomplete help text.
- Some target probes intentionally assume support based on version thresholds for in-tree GNU ld/gas. If version variables are wrong, many downstream feature macros can be wrong.
- Cross builds often cannot run test programs. The chunk sometimes guesses conservatively (`initfini_array=no`) but sometimes assumes support for selected targets such as AArch64 Linux or cross CET.
- The TLS Windows `@secrel32` safety check deliberately hard-fails when it cannot verify linker behavior; tool absence can make otherwise plausible configurations fail.
- Darwin tests depend on whether build/host binaries can execute across compatible architectures; false positives or false negatives affect ld64 feature macros.
- Plugin support checks rely on exported symbol inspection by `objdump -T` or `nm -g`; stripped or unusual host toolchains may require `-rdynamic` or may disable plugin support.
- The language scan sources arbitrary `config-lang.in` fragments from selected front ends, so malformed language metadata can abort configure or produce incorrect `Make-hooks`.
- `Make-hooks`, `.gdbinit`, `option-includes.mk`, and `gcc-driver-name.h` are overwritten unconditionally.
- The LoongArch `.dtprelword` generated block appears suspicious in this generated configure text: the `then` branch contains assembly-looking lines instead of assigning `gcc_cv_as_loongarch_dtprelword=yes`, and the later define condition uses `!= yes`. This may be intentional output from a broken macro expansion or a generation artifact that needs comparison with `configure.ac`.
- The s390 excess-float-precision block is incomplete in this chunk; final defaults, macro definitions, and error handling are not visible here.

## Unresolved Cross-Chunk References

- Previous chunk computes `gif` and likely starts the GNU indirect-function support probe that this chunk finishes with `HAVE_GNU_INDIRECT_FUNCTION`.
- Previous chunks define most tool variables, target classification variables, Autoconf helpers, `enable_languages`, `target_header_dir`, linker kind flags, and assembler mode flags used throughout.
- Later chunk continues from the visible `ac_fn_cxx_try_compile` inside `gcc_cv_float_t_clamped_to_double` and should determine:
  - The final value of `gcc_cv_float_t_clamped_to_double`.
  - Whether `enable_s390_excess_float_precision` becomes old or new model.
  - Any macro emitted for s390 excess float precision.
- Later chunks also likely perform final `AC_SUBST` expansion, `config.status` generation, and output file creation that consume the variables assembled in this chunk.


### chunk_a3ccbf3ae3fc_0005 lines 35180-36902

# Chunk Research: chunk_a3ccbf3ae3fc_0005

Source path: `sources/gcc/gcc/configure`
Line range: 35180-36902

## Scope

This chunk covers the final configure-time feature checks in `gcc/configure` and the generated machinery that writes and optionally runs `config.status`. It starts at the tail of the s390 excess floating-point precision probe, then handles x86 `-mfentry` defaulting, `perf` discovery and AArch64 AFDO profiler selection, linker hardening option detection, `-fhardened` availability, cache serialization, `LIBOBJS` normalization, an Automake conditional sanity check, and the emitted `config.status` script body.

Most of the chunk is generated Autoconf 2.69 shell code. The visible "APIs" are shell variables, generated `confdefs.h` macros, generated `config.status` options and tags, and configuration side effects such as output files, headers, links, dependency directories, and PO Makefiles.

## APIs And Configuration Outputs

- `ENABLE_S390_EXCESS_FLOAT_PRECISION` is defined in `confdefs.h` when the earlier s390 target-libc behavior probe concludes that `float_t` is clamped to double.
- `--enable-x86-64-mfentry` accepts `yes`, `no`, or `auto`. Invalid values call `as_fn_error`. In `auto`, GNU x86 targets matching `i?86-*-*gnu*` or `x86_64-*-*gnu*` default to `yes`; `ENABLE_X86_64_MFENTRY` is emitted as `1` or `0`.
- `PERF` is discovered with an Autoconf path search for `perf`, cache variable `ac_cv_path_PERF`, and user override support when `PERF` is already an absolute path.
- `AFDO_PROFILER` defaults to `perf`. On `cpu_type=aarch64`, the chunk probes `perf record -j any,u` and `perf list` to select plain `perf` when BRBE appears usable, or `perf_spe` when `arm_spe` is listed and BRBE is not available.
- `HAVE_LD_NOW_SUPPORT` and `HAVE_LD_RELRO_SUPPORT` are emitted according to `ld_is_gold`, in-tree GNU ld version checks, or `$gcc_cv_ld --help` text containing `-z now` or `-z relro`.
- `HAVE_FHARDENED_SUPPORT` is emitted as `1` for `target_os` values matching `linux*` or `gnu*`, otherwise `0`.
- `ac_config_files` is extended with `$all_outputs`, and `ac_config_commands` is extended with `default`; these become part of `config.status`'s default instantiation set.
- `config.status` exposes command-line APIs including `--help`, `--version`, `--config`, `--quiet`, `--debug`, `--recheck`, `--file=FILE[:TEMPLATE]`, `--header=FILE[:TEMPLATE]`, and target tags such as `auto-host.h`, `depdir`, `gccdepdir`, `default-1`, `as`, `collect-ld`, `nm`, `dsymutil`, `clearcap.map`, `$all_outputs`, and `default`.
- The generated tag handlers can instantiate config files, config headers, config links, and config commands. Special command tags create dependency directories, build gettext PO files/Makefiles, chmod generated tool wrappers, create `cstamp-h`, and ensure common output directories exist.

## Control Flow

- Lines 35180-35203 close the s390 probe path: the cached probe result is printed, `CXXFLAGS` is restored, `enable_s390_excess_float_precision` is set from the probe or defaulted to `no`, and the macro is defined only for `yes`.
- Lines 35215-35242 parse and normalize `enable_x86_64_mfentry`, apply GNU x86 auto-defaulting, convert the boolean into `gif`, and append `ENABLE_X86_64_MFENTRY` to `confdefs.h`.
- Lines 35245-35307 perform `perf` lookup and AArch64-specific AFDO profiler detection. The AArch64 branch is conditional on both `PERF != no` and `cpu_type=aarch64`.
- Lines 35311-35375 perform independent feature checks for linker `-z now`, linker `-z relro`, and target support for `-fhardened`, appending one macro for each result.
- Lines 35377-35471 prepare output lists and serialize cache variables into `confcache`, filtering variables with embedded newlines, quoting cache assignments according to shell behavior, comparing against `$cache_file`, updating writable cache files atomically where possible, and removing the temporary cache file.
- Lines 35473-35500 finalize default `prefix`/`exec_prefix`, set `DEFS`, rewrite `LIBOBJS` and `LTLIBOBJS`, and verify that the `ENABLE_DARWIN_AT_RPATH` conditional has been defined.
- Lines 35502-35891 start writing `$CONFIG_STATUS`. The emitted script contains M4sh initialization, echo portability setup, path separator detection, helper functions, path helpers, symlink/copy capability detection, `mkdir -p` support, executable tests, and sed transforms for CPP and shell identifiers.
- Lines 35893-36159 append the `config.status` main body: log/version/usage text, configured file/header/link/command lists, option parsing, `--recheck` handling, config.log setup, init commands, target-to-action mapping, default action selection, and temporary-directory creation with cleanup traps.
- Lines 36160-36350 generate the AWK substitution machinery for `CONFIG_FILES`, including `@VAR@` substitution, `@file@` inclusion via `ac_subst_files`, carriage-return handling, and a VPATH cleanup sed script when `srcdir` is `.`.
- Lines 36352-36458 generate the AWK machinery for `CONFIG_HEADERS`, transforming `confdefs.h` into macro replacement tables and converting unmatched `#undef` entries into comments.
- Lines 36461-36867 emit the main `config.status` action loop. It parses tags by mode, finds input templates, creates output directories, computes build/source directory substitutions, then dispatches to file/header/link/command handlers and GCC-specific special commands.
- Lines 36870-36902 finish `config.status`, check write success, optionally execute it unless `no_create=yes`, restore config logging, propagate config.status failure, and finally warn about unrecognized configure options when option checking is enabled.

## State And Invariants

- `CXXFLAGS` must be restored after the s390 probe; the chunk preserves this with `CXXFLAGS="$saved_CXXFLAGS"` before leaving the target-specific block.
- The `enable_x86_64_mfentry` state has three accepted input values but is reduced to a numeric macro. Any value except final `yes` becomes `0`, including unresolved `auto` on non-GNU x86 targets.
- `PERF` is both an input override and an output variable assigned from `ac_cv_path_PERF`. `AFDO_PROFILER` is mutable state consumed later through substitutions outside this visible control block.
- Linker support booleans are conservative by default (`no`) and become `yes` only through recognized gold, in-tree GNU ld version, or explicit `$gcc_cv_ld --help` evidence.
- Cache writing intentionally drops variables containing newlines and treats `ac_cv_env_*` differently from other cache variables so environment cache entries can be overridden on reload.
- `LIBOBJS` and `LTLIBOBJS` are normalized from object names into `${LIBOBJDIR}`-prefixed object and libtool object lists using `$ac_objext` and `$U`.
- `CONFIG_STATUS` defaults to `./config.status`; it is temporarily added to `ac_clean_files` while being written, then `ac_clean_files` is restored.
- `config.status` relies on file descriptor `6` for user-visible output and file descriptor `5` for `config.log`. The parent configure script temporarily redirects FD 5 to `/dev/null` before invoking `config.status`.
- `config.status` uses `ac_need_defaults` to decide whether to instantiate all configured outputs or only explicitly requested tags/options.
- The generated temporary directory is created under the build tree with restrictive permissions and is normally removed by traps unless `--debug` is used.
- File generation is mostly atomic at the output-file level: config files write `$ac_tmp/out` then move it into place; config headers write `$ac_tmp/config.h` and compare before replacing.

## Dependencies

- Earlier chunks define or populate `target`, `target_os`, `cpu_type`, `CXXFLAGS`, `saved_CXXFLAGS`, `gcc_cv_float_t_clamped_to_double`, `ld_is_gold`, `in_tree_ld`, `gcc_cv_gld_major_version`, `gcc_cv_gld_minor_version`, `gcc_cv_ld`, `all_outputs`, `ac_subst_vars`, `ac_subst_files`, `confdefs.h`, `cache_file`, `LIBOBJS`, `ac_objext`, `ENABLE_DARWIN_AT_RPATH_TRUE/FALSE`, and many Autoconf helper variables.
- Runtime tools used by this chunk include the shell, `perf`, `grep`, `sed`, `sort`, `diff`, `mv`, `cat`, `chmod`, `expr`, `basename`, `dirname`, `ln`, `cp`, `mkdir`, `mktemp`, `tr`, `hostname` or `uname`, and `awk`.
- Generated `config.status` depends on templates and sources such as `config.in`, `exec-tool.in`, `$all_outputs` templates, `${srcdir}/config/$clearcap_map`, `$ac_aux_dir/mkinstalldirs`, PO directory files `POTFILES.in`, `LINGUAS`, `Makevars`, and `Rules-*`.
- Gettext PO Makefile generation depends on `ALL_LINGUAS`, `LINGUAS`, `OBSOLETE_ALL_LINGUAS`, `POTFILES.in`, and the convention that PO `Makefile.in` is generated from `Makefile.in.in`.
- Header generation depends on `confdefs.h` being complete before `config.status` is written, because the chunk embeds transformed macro definitions into `defines.awk`.
- The final invocation depends on `no_create` and `silent`, and on `$SHELL $CONFIG_STATUS` being executable enough to instantiate files in the current build directory.

## Risks

- Chunk-boundary risk: the line range starts inside the s390 floating-point precision configure logic. The compiler/link/run test that computes `gcc_cv_float_t_clamped_to_double` is outside this chunk.
- The AArch64 `perf` tests execute host commands during configure. `perf record -j any,u -o /dev/null /bin/true` can fail for permission, kernel, PMU, or container reasons unrelated to target capability, and the grep-based branch-stack error test is text-fragile.
- `test -x $PERF` is unquoted. A `PERF` override containing whitespace or shell metacharacters could break the test or command invocation; Autoconf path results normally avoid this.
- Linker option detection through `$gcc_cv_ld --help | grep` depends on help text spelling and may miss linkers that support an option without advertising it, or accept text from wrappers with different behavior.
- The in-tree GNU ld version checks rely on shell `test` operator precedence with mixed `-a` and `-o`, a common Autoconf idiom but easy to misread and fragile if version variables are unset or nonnumeric.
- `-fhardened` support is inferred only from `target_os` matching GNU/Linux, not from an actual compiler-driver option test in this chunk.
- Cache serialization intentionally mishandles or drops newline-containing values. That is documented locally but still means unusual cache values can disappear between configure runs.
- Much of `config.status` is generated shell/awk/sed code with heavy quoting and here-doc nesting. Small quoting edits can produce delayed failures when `config.status` runs rather than when `configure` writes it.
- The file/link handlers remove existing outputs before moving/linking replacements. Failures after removal can leave missing generated files.
- PO Makefile generation uses several unquoted variable expansions and sed substitutions derived from language lists and paths. It assumes conventional gettext file naming and trusted source-tree metadata.

## Unresolved Cross-Chunk References

- The beginning of the s390 excess floating-point precision check, including how `gcc_cv_float_t_clamped_to_double` is computed and cached, is before line 35180.
- The initial option parsing for `enable_s390_excess_float_precision`, `enable_x86_64_mfentry`, `no_create`, `silent`, `enable_option_checking`, and `ac_unrecognized_opts` is outside this chunk.
- The definitions and prior values of `all_outputs`, `CONFIG_HEADERS`, `CONFIG_LINKS`, `CONFIG_COMMANDS`, `ac_configure_args`, `ac_subst_vars`, `ac_subst_files`, `extrasub`, `clearcap_map`, `subdirs`, and `DEPDIR` are produced earlier by configure generation.
- The generated output templates and inputs referenced by `config.status` are outside this chunk, so the exact files created by `$all_outputs` and their substitutions require cross-file research.
- The consumers of emitted macros such as `ENABLE_X86_64_MFENTRY`, `ENABLE_S390_EXCESS_FLOAT_PRECISION`, `HAVE_LD_NOW_SUPPORT`, `HAVE_LD_RELRO_SUPPORT`, and `HAVE_FHARDENED_SUPPORT` are in generated headers and GCC source outside this shell slice.
- The subsequent behavior after line 36902 is outside this chunk; this slice ends immediately after the unrecognized-option warning block.

