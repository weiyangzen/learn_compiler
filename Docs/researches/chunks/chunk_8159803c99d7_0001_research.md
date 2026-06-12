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
