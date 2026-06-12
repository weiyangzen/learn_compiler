# Chunk Research: chunk_30d8db12d553_0001

Source path: `sources/gcc/libgomp/configure`  
Line range: 1-9137

## Scope and Purpose

This chunk is the opening portion of the generated GNU Autoconf 2.69 `configure` script for GCC's `libgomp` runtime package, identified here as `GNU Offloading and Multi Processing Runtime Library 1.0`. It initializes a portable shell runtime, parses user options, establishes package/build metadata, validates the source and build directories, selects build tools, starts compiler and libtool probing, and begins platform-specific C/PIC/shared-library capability detection.

The file is generated shell code rather than hand-authored library logic. The APIs exposed by this chunk are mainly configure-time command-line options, environment variables, generated shell helper functions, cache variables, and Makefile/config substitution variables used by later `config.status`, Makefile generation, and libtool generation logic.

## Configure-Time Interface

User-facing options registered or handled in this chunk include standard Autoconf installation and system options plus libgomp/GCC/libtool options:

- Standard options: `--help`, `--version`, `--quiet`, `--silent`, `--cache-file`, `--config-cache`, `--no-create`, `--no-recursion`, `--srcdir`, `--prefix`, `--exec-prefix`, installation directory options, `--build`, `--host`, and `--target`.
- Libgomp/GCC options: `--enable-version-specific-runtime-libs`, `--enable-generated-files-in-srcdir`, `--enable-multilib`, `--with-toolexeclibdir`, `--enable-werror`, `--with-gcc-major-version-only` is listed but not handled in this range.
- Automake options: `--enable-silent-rules`, `--enable-dependency-tracking`.
- Libtool options: `--enable-shared`, `--enable-static`, `--with-pic`, `--enable-fast-install`, `--with-gnu-ld`, `--disable-libtool-lock`, and `--enable-darwin-at-rpath` is listed but not handled in this range.
- Libgomp feature options listed for later handling but not implemented in this chunk include `--enable-maintainer-mode`, `--enable-linux-futex`, `--enable-tls`, `--enable-symvers`, and `--enable-cet`.

Influential environment variables declared as precious in this range are `build_alias`, `host_alias`, `target_alias`, `CPP`, `CPPFLAGS`, `FC`, `FCFLAGS`, `LDFLAGS`, and `LIBS`. `CC` and `CFLAGS` are deliberately handled outside the normal precious-variable mechanism for multilib correctness.

## Shell Helper APIs

The chunk defines reusable M4sh/Autoconf helper functions:

- `as_fn_unset VAR`: portable unset.
- `as_fn_set_status STATUS`: sets `$?` via `return`.
- `as_fn_exit STATUS`: exits safely even under traps or `set -e`.
- `as_fn_mkdir_p`: creates `$as_dir`, falling back through `mkdir`, `dirname`, `expr`, and `sed`.
- `as_fn_executable_p FILE`: executable regular-file test.
- `as_fn_append VAR VALUE`: optimized append, using `+=` when supported.
- `as_fn_arith ARG...`: arithmetic with shell arithmetic or `expr`.
- `as_fn_error STATUS ERROR [LINENO LOG_FD]`: formatted fatal error with optional `config.log` line context.

Autoconf test helpers defined here include:

- `ac_fn_c_try_compile`, `ac_fn_c_try_cpp`, `ac_fn_c_try_link`, and `ac_fn_c_try_run`.
- `ac_fn_c_check_header_compile`, `ac_fn_c_check_header_mongrel`, `ac_fn_c_check_func`, `ac_fn_c_compute_int`, and `ac_fn_c_check_type`.
- `ac_fn_fc_try_compile` and `ac_fn_fc_try_link`, which are defined before Fortran handling appears later.

These helpers communicate mostly through global shell state: `ac_ext`, `ac_compile`, `ac_link`, `ac_cpp`, `ac_objext`, `ac_exeext`, `cross_compiling`, warning flags, `confdefs.h`, `conftest.*`, cache variables, and `config.log` file descriptor 5.

## Control Flow

The top-level control flow in this chunk is:

1. Normalize shell behavior for Bourne compatibility, zsh quirks, locale, `IFS`, `PATH_SEPARATOR`, `CDPATH`, and noisy environment variables.
2. Locate the running script and, if needed, re-execute under a better `CONFIG_SHELL`.
3. Define portable shell helpers and discover primitive utilities such as `expr`, `basename`, `dirname`, `ln -s`, `mkdir -p`, and echo behavior.
4. Initialize package identity, default directories, substitution lists, accepted user options, and precious variables.
5. Parse command-line options manually, validate unrecognized options, validate absolute directory arguments, and initialize `build`, `host`, `target`, and early `cross_compiling` state.
6. Discover `srcdir`, validate the unique source file via `ac_unique_file`, save precious environment variables into cache-tracking state, and emit help/version output when requested.
7. Define Autoconf compile/link/preprocess/run helpers, open `config.log`, install cleanup traps, initialize `confdefs.h`, load `config.site`, and load or create the cache file.
8. Enter the main script body, request `config.h`, process early libgomp options, find the auxiliary directory, and canonicalize build/host/target via `config.guess` and `config.sub`.
9. Initialize Automake support: install tools, sanity checks, `missing`, `install-sh`, `strip`, `mkdir`, `awk`, `make`, silent rules, package identity, tar helpers, and `rm -f` behavior.
10. Configure multilib and target library install directories, including `toolexecdir`, `toolexeclibdir`, and `multi_basedir`.
11. Select and validate the C compiler, compiler flags, executable/object suffixes, GNU C status, ISO C89 mode, `-c -o` support, dependency tracking mode, and warning policy.
12. Find `ar`, `ranlib`, `makeinfo`, libtool support tools, `sed`, `grep`, `egrep`, `fgrep`, `ld`, `nm`/`dumpbin`, `objdump`, and optional LTO/LLVM plugin support.
13. Start libtool configuration: maximum command length, shell feature checks, reload commands, dependency-library recognition, C preprocessor sanity, static archive commands, symbol extraction, Darwin helper tools/flags, ANSI/header checks, shared/static/PIC/fast-install options, libtool output path, object directory, file magic, compiler boilerplate, and C compiler PIC flag selection.
14. The chunk ends in the middle of the libtool check for whether the chosen PIC flag actually works.

## State and Substitutions

Major output substitution variables initialized or populated in this chunk include:

- Package and install state: `PACKAGE`, `VERSION`, `PACKAGE_*`, `prefix`, `exec_prefix`, `bindir`, `libdir`, `includedir`, `toolexecdir`, `toolexeclibdir`, `multi_basedir`.
- Canonical system state: `build`, `build_cpu`, `build_vendor`, `build_os`, `host`, `host_cpu`, `host_vendor`, `host_os`, `target`, `target_cpu`, `target_vendor`, `target_os`, `target_alias`, `host_alias`, `build_alias`.
- Automake state: `INSTALL`, `INSTALL_PROGRAM`, `INSTALL_SCRIPT`, `INSTALL_DATA`, `MKDIR_P`, `mkdir_p`, `AWK`, `SET_MAKE`, `AM_*`, `DEPDIR`, `CCDEPMODE`, `am__fastdepCC_*`, `BUILD_INFO_*`, `GENINSRC_*`.
- Compiler/tool state: `CC`, `CFLAGS`, `CPP`, `CPPFLAGS`, `EXEEXT`, `OBJEXT`, `GCC`, `AR`, `AR_FLAGS`, `RANLIB`, `STRIP`, `MAKEINFO`, `LD`, `NM`, `DUMPBIN`, `OBJDUMP`, `LLVM_CONFIG`.
- Libtool state: `LIBTOOL`, `LIBTOOL_DEPS`, `ltmain`, `lt_cv_*` cache variables, `with_gnu_ld`, `enable_shared`, `enable_static`, `pic_mode`, `enable_fast_install`, `objdir`, `LT_OBJDIR`, `MAGIC_CMD`, `deplibs_check_method`, `reload_cmds`, `old_archive_cmds`, `old_postinstall_cmds`, `lt_prog_compiler_wl`, `lt_prog_compiler_pic`, `lt_prog_compiler_static`.

`confdefs.h` is progressively appended with `PACKAGE_*`, `PACKAGE`, `VERSION`, `STDC_HEADERS`, standard `HAVE_*` header macros, `HAVE_DLFCN_H`, and `LT_OBJDIR`.

The trap installed around line 2450 is important global state: on exit or signal it writes cache variables, output variables, file substitutions, `confdefs.h`, signal state, and exit status to `config.log`, then removes `conftest*`, `confdefs*`, `conf$$*`, and `$ac_clean_files`.

## Dependencies

External commands and files used by this chunk include:

- POSIX shell commands and utilities: `sh`, `printf`, `print`, `echo`, `expr`, `sed`, `tr`, `hostname`, `uname`, `basename`, `dirname`, `rm`, `mkdir`, `rmdir`, `ln`, `cp`, `chmod`, `ls`, `sleep`, `sort`, `uniq`, `diff`, and `grep` variants.
- GCC source-tree auxiliary scripts: `install-sh`, `install.sh`, or `shtool`; `config.guess`; `config.sub`; `missing`; `depcomp`; `ltmain.sh`.
- Build tools: `make`, `awk`, `strip`, `gcc`/`cc`/`cl.exe`, `ar`, `ranlib`, `makeinfo`, `ld`, `nm`, `dumpbin`, `objdump`, `file`, optional `llvm-config`, and Darwin tools `dsymutil`, `nmedit`, `lipo`, `otool`, `otool64`.
- Compiler-generated temporary files: `conftest.*`, `confdefs.h`, `config.log`, `conftest.dir`, `.libs`, and temporary archive/shared-library probes.
- Optional site/cache inputs: `$CONFIG_SITE`, `$prefix/share/config.site`, `$prefix/etc/config.site`, `$cache_file`.

Several variables referenced in this range are supplied by top-level GCC configure machinery or later generated code, including `with_cross_host`, `with_target_subdir`, `with_multisrctop`, `with_multisubdir`, `ac_unique_file`, `ac_subdirs_all`, `ac_executable_extensions`, and many `lt_*` variables later expanded into the generated libtool script.

## Libgomp-Specific Behavior Visible Here

The chunk establishes libgomp package identity and several install/build policy decisions:

- `PACKAGE='libgomp'` and `VERSION='1.0'` are set for Automake and config headers.
- `--enable-version-specific-runtime-libs` selects a GCC-versioned install path under `$(libdir)/gcc/$(target_alias)/$(gcc_version)$(MULTISUBDIR)`.
- Without version-specific runtime libraries, cross-host builds install under `$(exec_prefix)/$(target_alias)/lib` or a user-provided `--with-toolexeclibdir`, while native/default builds use `$(libdir)` plus the compiler-reported multi-os directory.
- `--enable-generated-files-in-srcdir` controls `GENINSRC_TRUE/FALSE`, intended for release/pre-release generation of generated source/manual files.
- `--enable-werror` defaults to enabling `-Werror` under GCC unless explicitly disabled; `XCFLAGS` also receives `-Wall` under GCC.
- `--enable-multilib` defaults to `yes`; multilib subdirectories can force `cross_compiling=maybe` even when the default configuration is native.

Most OpenMP/runtime feature detection is not yet reached in this chunk, although output variables such as lock sizes, Fortran kind values, futex/TLS/symbol-versioning conditionals, plugin flags, and offload variables are predeclared in `ac_subst_vars`.

## Risks and Edge Cases

- This generated script is highly order-dependent. The libtool section explicitly warns that its macros lack encapsulation and should not be reordered.
- Cache consistency is strict for precious variables. If cached `CPP`, `CPPFLAGS`, `FC`, `FCFLAGS`, `LDFLAGS`, or `LIBS` differ from current values beyond whitespace, configure aborts and asks for `make distclean` or cache removal.
- Paths with unsafe shell characters in the build directory or `srcdir` abort configuration; whitespace in `pwd` only warns for libtool but may still cause fragile behavior.
- Several probes execute generated binaries when not cross-compiling; if cross-compiling is not declared with `--host`, configure aborts when it cannot run a test executable.
- Tool fallback can silently pick unprefixed tools in cross builds, only warning once. That can produce wrong archives or symbol tables if host-prefixed tools are absent.
- LTO plugin handling mutates `AR` and `RANLIB` by appending `--plugin` when supported. Misdetected plugins can affect archive creation beyond this chunk.
- `enable_werror` can make warning-producing compiler probes fail, although Autoconf/libtool attempts to compare against known boilerplate in some tests.
- The cleanup trap removes broad temporary patterns in the build directory. Generated code assumes these names are reserved for configure.
- `--with-toolexeclibdir` trailing slash normalization is simple `sed` string handling; unusual but valid path syntax may not round-trip exactly.
- The chunk ends while checking whether `lt_prog_compiler_pic` works. State such as `lt_cv_prog_compiler_pic_works`, `lt_prog_compiler_pic`, and later `enable_shared` decisions are incomplete at this boundary.

## Unresolved Cross-Chunk References

- `ac_unique_file` is required for source-directory validation but is assigned outside the visible range.
- `ac_subdirs_all` is used for recursive help but no subdirectory list is populated in this chunk.
- `with_cross_host`, `with_target_subdir`, `with_multisrctop`, and `with_multisubdir` come from GCC top-level/multilib configuration and are consumed further after this chunk.
- `gcc_version`, `MULTISUBDIR`, and `get_gcc_base_ver` are referenced or predeclared for install-path substitution but are resolved later.
- Predeclared libgomp outputs for Fortran support, OpenMP lock sizes/kinds, offload plugins, futex/TLS/CET/symbol-versioning, `CPU_COUNT`, `FLOCK`, `SYSROOT_CFLAGS_FOR_TARGET`, and versioned shared libraries are not computed in this chunk.
- The libtool C tag setup continues past line 9137, including the result of the PIC flag test, shared-library link commands, final `enable_shared`/`enable_static` reconciliation, generated `libtool` content, and `config.status` emission.
- Fortran compiler probing starts later despite Fortran helper functions being defined here.
