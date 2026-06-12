# Chunk Research: chunk_e75282e0124e_0001

Source path: `sources/gcc/libgfortran/configure`
Line range: 1-9092

## Scope and Role

This chunk covers the beginning and early middle of the generated Autoconf script for GCC's `libgfortran` runtime. It starts with the portable shell bootstrap, option parsing, help/version output, reusable Autoconf probe functions, cache/config logging setup, and initial `confdefs.h` population. It then enters the main configure body, canonicalizes build/host/target triplets, sets up Automake and multilib state, discovers the C compiler and common build tools, seeds many libgfortran header/function probes for later checks, configures core libgfortran feature flags, and begins Libtool setup.

The chunk ends inside Darwin/Rhapsody Libtool tool discovery after a prefixed `dsymutil` probe. The remainder of the Libtool Darwin tool setup and later libgfortran runtime probes continue after line 9092.

## Visible APIs and Probe Functions

- M4sh helper functions defined here include `as_fn_unset`, `as_fn_set_status`, `as_fn_exit`, `as_fn_mkdir_p`, `as_fn_executable_p`, `as_fn_append`, `as_fn_arith`, and `as_fn_error`.
- C probe helpers include `ac_fn_c_try_compile`, `ac_fn_c_try_cpp`, `ac_fn_c_try_run`, `ac_fn_c_try_link`, `ac_fn_c_check_header_mongrel`, `ac_fn_c_check_header_compile`, `ac_fn_c_check_func`, `ac_fn_c_check_type`, `ac_fn_c_compute_int`, and `ac_fn_c_check_member`.
- Fortran probe helpers defined but not yet heavily used in this chunk include `ac_fn_fc_try_compile` and `ac_fn_fc_try_link`.
- User-facing configure options parsed or documented in this chunk include standard directory/program options plus `--enable-version-specific-runtime-libs`, `--enable-silent-rules`, `--enable-maintainer-mode`, `--enable-multilib`, `--enable-dependency-tracking`, `--enable-cet`, `--enable-symvers`, Libtool shared/static/PIC/fast-install/lock options, `--enable-darwin-at-rpath`, `--enable-largefile`, `--enable-libquadmath-support`, `--with-build-libsubdir`, `--with-toolexeclibdir`, `--with-gnu-ld`, and `--with-gcc-major-version-only`.
- Output variables advertised in `ac_subst_vars` cover compiler and tool selections (`CC`, `CPP`, `FC`, `LD`, `AS`, `AR`, `RANLIB`, `NM`, `OBJDUMP`, `LLVM_CONFIG`, `DSYMUTIL`, etc.), Automake conditionals, Libtool outputs, libgfortran feature flags, install paths, multilib paths, pthread and quadmath variables, and generated object lists.

## Control Flow

- Lines 1-570 perform shell portability setup: force POSIX-ish behavior where possible, locate the running script, unset hostile environment variables, optionally re-exec under `CONFIG_SHELL`, select portable `echo`/`printf`, detect `ln -s` and `mkdir -p`, and initialize package metadata.
- Lines 899-1377 parse command-line options and `VAR=VALUE` assignments. The parser validates feature/package/env names, records unrecognized options according to `--enable-option-checking`, canonicalizes directory arguments, sets preliminary `build`, `host`, `target`, and captures "precious" environment variables for cache consistency.
- Lines 1381-1595 implement `--help`, recursive help, and `--version`; if one of these modes is requested the script exits before doing build probes.
- Lines 1596-2327 define reusable Autoconf test functions. These functions write `conftest` programs, compile/preprocess/link/run them, preserve log line numbers, and return shell status without directly mutating higher-level feature variables except through caller-supplied cache variable names.
- Lines 2328-2745 create and configure `config.log`, install cleanup/signal traps, seed `confdefs.h`, source site scripts, load or create the cache file, append initial header/function probe lists, and reject cache reuse if precious variables changed incompatibly.
- Lines 2746-2969 start the main body, find auxiliary scripts (`install-sh`, `config.guess`, `config.sub`), canonicalize build/host/target, compute `build_subdir`, `build_libsubdir`, `host_subdir`, `target_subdir`, and set target-prefixed program names when requested.
- Lines 2970-3592 initialize Automake: install program selection, build-environment sanity checks, missing/install helper paths, stripping, `mkdir -p`, `awk`, `make` behavior, silent rules, package identity, tar helpers, `rm -f` sanity, and maintainer mode.
- Lines 3593-3707 handle multilib and dependency-tracking setup. They compute `multi_basedir`, possibly turn `cross_compiling` to `maybe` for multilib subdirectories, set `LIBGFOR_IS_NATIVE`, create `default-1` and `depfiles` config commands, and discover make include syntax.
- Lines 3708-5234 discover and validate the C toolchain and preprocessor. The script searches prefixed and unprefixed `gcc`, `cc`, and `cl.exe`, tests whether linking is possible (`gcc_no_link`), computes executable/object suffixes, decides whether compiled programs can run, checks GNU C, default `CFLAGS`, C89 mode, `-c -o`, dependency style, `CPP`, `GREP`, `EGREP`, ANSI headers, common system headers, Minix/extension macros, and installation directories for runtime libraries.
- Lines 5235-5966 repeat the C compiler discovery path for the libgfortran-specific multilib-adjusted compiler context and re-evaluate dependency style. This repetition is intentional: comments say `CC` is forced away from precious-variable semantics so multilib-adjusted values are used.
- Lines 5975-6280 set GCC-dependent libgfortran flags and feature conditionals. With GCC, `AM_FCFLAGS`, `AM_CFLAGS`, and `CFLAGS` are strengthened; powerpc64le Linux with 16-byte long double enables `have_real_17`; x86 Linux probes CET and appends `-fcf-protection -mshstk`; symbol versioning is tested with GNU and Solaris mapfile styles; "minimal" mode is currently hard-disabled; integer/real kind lists are fixed; and `SECTION_FLAGS` is set if `-ffunction-sections -fdata-sections` works.
- Lines 6282-6948 begin Libtool support: find robust `SED`, `FGREP`, string printing command, GNU/non-GNU `ld`, probe `-mclear-hwcap`, discover `AS`, `AR`, `RANLIB`, and recheck whether make sets `$(MAKE)`.
- Lines 6977-8821 perform broad Libtool initialization: set Libtool macro version, find `ltmain.sh`, choose `NM` or `dumpbin`, detect name-lister interface, confirm symlink support, estimate max command-line length, check shell features, select object reload commands, find `OBJDUMP`, classify dependent-library checking by host OS, detect clang and `llvm-config`, discover LTO archive plugin options for `ar`/`ranlib`, set static archive commands, and validate the `nm` global-symbol parsing pipeline.
- Lines 8827-9092 parse `--enable-libtool-lock`, adjust `LD` for ABI-specific HPUX, IRIX, Linux/kFreeBSD, SCO, and Solaris cases, set `need_locks`, and enter Darwin/Rhapsody tool discovery, ending just after the prefixed `dsymutil` result is emitted.

## State and Generated Outputs

- Package identity is fixed as `PACKAGE_NAME='GNU Fortran Runtime Library'`, `PACKAGE_TARNAME='libgfortran'`, and `PACKAGE_VERSION='0.3'`. These are emitted to `confdefs.h`.
- Core shell state includes `SHELL`, `CONFIG_SHELL`, `PATH_SEPARATOR`, `IFS`, `as_me`, `as_myself`, `as_echo`, `as_echo_n`, `as_ln_s`, `as_mkdir_p`, `as_dirname`, `as_basename`, `as_expr`, and cleanup variables such as `ac_clean_files`.
- Configure mode state includes `prefix`, `exec_prefix`, directory variables, `program_transform_name`, `silent`, `srcdir`, `cache_file`, `no_create`, `no_recursion`, and `ac_configure_args`.
- Target/build state includes canonical and noncanonical `build`, `host`, `target`, their `*_cpu`, `*_vendor`, `*_os` components, `cross_compiling`, `ac_tool_prefix`, `build_subdir`, `build_libsubdir`, `host_subdir`, `target_subdir`, `multi_basedir`, and `LIBGFOR_IS_NATIVE`.
- Compiler/probe state includes `CC`, `CPP`, `CFLAGS`, `CPPFLAGS`, `LDFLAGS`, `LIBS`, `GCC`, `EXEEXT`, `OBJEXT`, `gcc_no_link`, `ac_cv_*` cache variables, `ac_header_list`, and `ac_func_list`.
- Automake state includes `INSTALL`, `INSTALL_PROGRAM`, `INSTALL_SCRIPT`, `INSTALL_DATA`, `STRIP`, `MKDIR_P`, `AWK`, `SET_MAKE`, `AM_DEFAULT_VERBOSITY`, `AM_V`, `AM_DEFAULT_V`, `MAINTAINER_MODE_TRUE/FALSE`, `AMDEP_TRUE/FALSE`, `CCDEPMODE`, and fast-dependency conditionals.
- Libgfortran-specific state visible here includes `AM_FCFLAGS`, `AM_CFLAGS`, `HAVE_REAL_17_TRUE/FALSE`, `CET_FLAGS`, `LIBGFOR_USE_SYMVER_*`, `LIBGFOR_MINIMAL_*`, `LIBGOMP_CHECKED_INT_KINDS`, `LIBGOMP_CHECKED_REAL_KINDS`, `SECTION_FLAGS`, `HWCAP_LDFLAGS`, `HAVE_HWCAP_TRUE/FALSE`, `toolexecdir`, and `toolexeclibdir`.
- Libtool state includes `LD`, `with_gnu_ld`, `lt_cv_prog_gnu_ld`, `AS`, `AR`, `AR_FLAGS`, `RANLIB`, `NM`, `DUMPBIN`, `OBJDUMP`, `max_cmd_len`, `reload_cmds`, `deplibs_check_method`, `file_magic_cmd`, `plugin_option`, `old_archive_cmds`, `old_postinstall_cmds`, `LTCC`, `LTCFLAGS`, `lt_cv_sys_global_symbol_pipe`, `enable_libtool_lock`, and `need_locks`.
- Side effects in the build directory include temporary `conftest*`, `confdefs.h`, `config.log`, optional cache file creation, a touched `libgfortran.spec`, and `ac_config_commands` entries for `default-1` and `depfiles`.

## Dependencies

- The script depends on POSIX-like shell behavior but contains extensive fallbacks for older Bourne shells, zsh quirks, MSYS/DJGPP behavior, nonstandard `echo`, and non-GNU utilities.
- It requires GCC tree auxiliary scripts under `srcdir`, `srcdir/..`, or `srcdir/../..`: `install-sh`/`install.sh`/`shtool`, `config.guess`, `config.sub`, `missing`, `depcomp`, and `ltmain.sh`.
- Host tools discovered or required in this chunk include `hostname`, `uname`, `sed`, `grep`, `egrep`, `fgrep`, `awk`, `make`, `rm`, `mkdir`, `strip`, `ld`, `as`, `ar`, `ranlib`, `nm`, `objdump`, optional `dumpbin`, optional `llvm-config`, and platform tools such as `/usr/bin/file`, `sysctl`, or `sysconfig`.
- Compiler tests depend on the selected C compiler's ability to preprocess, compile, link, and sometimes run `conftest` programs. If link tests are impossible, `gcc_no_link=yes` forces cross-compiling behavior and later link probes call `as_fn_error` if they are attempted.
- Libgfortran install path logic depends on GCC compiler driver support for `-print-multi-os-directory`.
- CET and long-double tests depend on GCC/assembler target macros and instruction support. Symbol versioning depends on linker mapfile syntax and shared-library link support.
- LTO plugin discovery depends on compiler driver `--print-file-name` or `--print-prog-name`, optional `llvm-config --libdir`, and `ar`/`ranlib` accepting `--plugin`.

## Risks and Invariants

- This is generated shell code; local edits to the script can be overwritten by regenerating from Autoconf/Automake/Libtool sources. Behavioral fixes normally belong in the corresponding `.m4` or `configure.ac` inputs.
- Many probes write and delete broad `conftest*` names in the current build directory. Interrupt handling tries to clean these, but unexpected external files matching these patterns would be at risk during configure execution.
- Cache consistency is strict for precious variables. Reusing `config.cache` after changing `CC`, `CFLAGS`, `LDFLAGS`, `LIBS`, `CPPFLAGS`, `CPP`, `FC`, or `FCFLAGS` can abort with a "run make distclean and/or rm cache" error.
- The `gcc_no_link` state is a major control-flow switch. Once link tests are prohibited, helpers like `ac_fn_c_check_func` and several Libtool/libgfortran feature probes intentionally error if invoked.
- `cross_compiling=maybe` is used as a transitional state for host mismatch or multilib cases. Later run tests may turn it into `yes` or error if compiled programs cannot run and `--host` was not supplied.
- The script intentionally modifies `CFLAGS` for feature probes and then restores or resets it. One visible comment calls the `-ffunction-sections -fdata-sections` restoration path "suspicious"; if `CFLAGS` was initially unset, that probe clears `CFLAGS` after testing.
- The HWCAP probe sets `LDFLAGS="$LFLAGS -mclear-hwcap"` using `LFLAGS`, not `LDFLAGS`, in this generated script section. If `LFLAGS` is unset, this drops the saved linker flags for the probe, then restores `LDFLAGS` afterward.
- Libtool tool discovery repeatedly reuses and mutates `AR`, `RANLIB`, `LD`, and plugin options. A failed plugin trial clears plugin state; a successful one may append `--plugin` to archive tools if they support it.
- Several host-specific branches assume `/usr/bin/file` output formats to decide ABI-specific linker flags. Misclassification can produce incorrect `LD` emulation options for multilib or cross builds.
- `srcdir` and current directory names with unsafe characters are rejected early; whitespace in `pwd` is warned against for Libtool rather than universally rejected.

## Unresolved Cross-Chunk References

- The chunk stops inside Darwin/Rhapsody Libtool setup. Unprefixed `dsymutil` fallback, `nmedit`, `lipo`, `otool`, `otool64`, Darwin `@rpath` handling, and later shared-library rules continue after line 9092.
- The seeded `ac_header_list` and `ac_func_list` include many libgfortran runtime capabilities, but the actual bulk header/function checks for entries such as `sys/random.h`, `getentropy`, `strtof128`, locale APIs, and file/time/process APIs occur later.
- `FC`/`FCFLAGS` are declared precious and Fortran compile/link helpers are defined, but Fortran compiler discovery and Fortran-specific runtime checks are outside this visible range.
- Quadmath, pthread, CAF/shared-memory, IEEE/FPU, large-file, math-library, and final `config.status` generation are advertised by variables/options here but are not resolved in this chunk.
- The Automake conditionals set in this chunk are only consumed when `config.status` substitutes generated Makefiles later in the script.
- `ac_config_commands` records `default-1` and `depfiles`, but the command bodies that execute these entries are generated later.
