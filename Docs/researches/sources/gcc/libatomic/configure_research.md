# Research: sources/gcc/libatomic/configure

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_16937886d116_0001: lines 1-9091
- chunk_1683ae38d850_0002: lines 9092-17929
- chunk_8bff64f0ae54_0003: lines 17930-19138

## Synthesized Findings

### chunk_16937886d116_0001 lines 1-9091

# Chunk Research: chunk_16937886d116_0001

Source: `sources/gcc/libatomic/configure`, lines 1-9091.

## Scope

This chunk is the first part of the generated GNU Autoconf 2.69 `configure` script for GCC's `libatomic` package. It covers shell portability bootstrap, option parsing, help/version output, Autoconf probe helper functions, `config.log` setup, GCC/libatomic-specific top-level configuration options, canonical build/host/target detection, Automake initialization, C compiler discovery, dependency tracking, early Libtool setup, tool discovery, C preprocessor and header checks, and the beginning of Libtool compiler/PIC policy. The line range ends inside the platform case that chooses `lt_prog_compiler_pic` and related flags, so the Libtool compiler-flag setup is only partially visible here.

## APIs and Entry Points

- The script itself is the command-line API. It accepts standard Autoconf options such as `--help`, `--version`, `--prefix`, `--exec-prefix`, `--build`, `--host`, `--target`, `--srcdir`, `--cache-file`, `--no-create`, and `--no-recursion`.
- Package-specific user options declared in `ac_user_opts` include `--enable-version-specific-runtime-libs`, `--enable-generated-files-in-srcdir`, `--enable-silent-rules`, `--enable-multilib`, `--with-toolexeclibdir`, `--enable-dependency-tracking`, `--enable-shared`, `--enable-static`, `--with-pic`, `--enable-fast-install`, `--with-gnu-ld`, `--disable-libtool-lock`, `--enable-darwin-at-rpath`, `--enable-maintainer-mode`, `--enable-symvers`, `--disable-werror`, `--enable-cet`, and `--with-gcc-major-version-only`.
- Influential environment/configure variables visible in this chunk include `CC`, `CFLAGS`, `CPP`, `CPPFLAGS`, `LDFLAGS`, `LIBS`, `CCAS`, `CCASFLAGS`, `AR`, `NM`, `RANLIB`, `STRIP`, `LD`, `SED`, `GREP`, `EGREP`, `FGREP`, `OBJDUMP`, `DUMPBIN`, `LLVM_CONFIG`, `DSYMUTIL`, `NMEDIT`, `LIPO`, `OTOOL`, and `OTOOL64`.
- Shell helper APIs defined near the start:
  - `as_fn_unset`, `as_fn_set_status`, `as_fn_exit`, `as_fn_mkdir_p`, `as_fn_executable_p`, `as_fn_append`, `as_fn_arith`, and `as_fn_error`.
  - Libtool echo/path helpers later include `func_fallback_echo` and `func_echo_all`.
- Autoconf C probe helpers defined in this range:
  - `ac_fn_c_try_compile`
  - `ac_fn_c_try_cpp`
  - `ac_fn_c_try_link`
  - `ac_fn_c_check_header_compile`
  - `ac_fn_c_try_run`
  - `ac_fn_c_check_func`
  - `ac_fn_c_check_type`
  - `ac_fn_c_compute_int`
  - `ac_fn_c_check_header_mongrel`
- Output contracts seeded in this range include `ac_config_headers="$ac_config_headers auto-config.h"` and `ac_config_commands` entries `default-1` and `depfiles`. Final `config.status` generation is outside this chunk.

## State

- Global shell state is normalized for portability: `LC_ALL=C`, `LANGUAGE=C`, `CDPATH` unset, `BASH_ENV`/`ENV` neutralized, `IFS` standardized, `SHELL` exported, and `CONFIG_SHELL` re-exec support guarded by `_as_can_reexec`.
- Package identity is set to `PACKAGE_NAME='GNU Atomic Library'`, `PACKAGE_TARNAME='libatomic'`, `PACKAGE_VERSION='1.0'`, and `PACKAGE_URL='http://www.gnu.org/software/libatomic/'`.
- `ac_subst_vars` records a large substitution surface for later `config.status`, including variables whose values are not computed until later chunks, such as architecture conditionals, symbol-versioning conditionals, `SIZES`, and `get_gcc_base_ver`.
- Command-line parsing populates `prefix`, `exec_prefix`, install directories, program name transforms, `build_alias`, `host_alias`, `target_alias`, `enable_*`, `with_*`, `cache_file`, `srcdir`, `silent`, `no_create`, and `no_recursion`.
- Cross-compilation state begins as `cross_compiling=no`, may become `maybe` from `--host`, and is later finalized by trying to run a compiled `conftest`.
- Source and build identity state is canonicalized into `build`, `build_cpu`, `build_vendor`, `build_os`, `host`, `host_cpu`, `host_vendor`, `host_os`, `target`, `target_cpu`, `target_vendor`, and `target_os`.
- `confdefs.h` accumulates preprocessor definitions such as `PACKAGE_*`, `PACKAGE`, `VERSION`, `STDC_HEADERS`, `HAVE_*` header macros, and `LT_OBJDIR`.
- `config.log` is opened on file descriptor 5, and a trap records cache variables, substitutions, `confdefs.h`, signal state, and exit status before deleting `conftest*`, `confdefs*`, `conf$$*`, and `ac_clean_files`.
- Libatomic-specific state includes:
  - `GENINSRC_TRUE/FALSE` from `--enable-generated-files-in-srcdir`.
  - `multilib`, `multi_basedir`, and `cross_compiling=maybe` adjustment for multilib subdirectories.
  - `toolexecdir` and `toolexeclibdir`, derived from `--enable-version-specific-runtime-libs`, `with_cross_host`, `--with-toolexeclibdir`, and `$CC -print-multi-os-directory`.
  - `__libatomic_save_CFLAGS__`, `XCFLAGS`, and `CFLAGS` modified to include `-fno-link-libatomic` during configure tests.
- Libtool state initialized here includes `macro_version='2.2.7a'`, `macro_revision='1.3134'`, `ltmain`, `enable_shared`, `enable_static`, `pic_mode`, `enable_fast_install`, `LIBTOOL='$(SHELL) $(top_builddir)/libtool'`, `objdir`, `old_archive_cmds`, `reload_cmds`, `deplibs_check_method`, `file_magic_cmd`, `max_cmd_len`, `need_locks`, `lt_prog_compiler_no_builtin_flag`, `lt_prog_compiler_wl`, `lt_prog_compiler_pic`, and `lt_prog_compiler_static`.

## Dependencies

- The script depends on a POSIX-like shell and includes extensive fallback paths for older `sh`, `zsh`, `ksh`, MKS, DJGPP, MSYS, and Solaris behavior.
- Standard external tools are probed or used directly: `sed`, `expr`, `basename`, `dirname`, `printf`, `print`, `echo`, `tr`, `grep`, `sort`, `uniq`, `diff`, `ls`, `rm`, `mkdir`, `ln`, `cp`, `mv`, `chmod`, `sleep`, `hostname`, `uname`, `make`, `awk`, `tar`, `file`, `getconf`, and platform tools such as `sysctl`.
- GCC build auxiliary scripts are required from `$srcdir`, `$srcdir/..`, or `$srcdir/../..`: `install-sh`/`install.sh`/`shtool`, `config.guess`, `config.sub`, `missing`, `depcomp`, `compile`, and `ltmain.sh`.
- Toolchain probes depend on the selected or discovered compiler and binutils-like tools: `gcc`, `cc`, `cl.exe`, `ar`, `nm`, `ranlib`, `strip`, `ld`, `objdump`, `dumpbin`, `llvm-config`, and Darwin-specific `dsymutil`, `nmedit`, `lipo`, `otool`, and `otool64`.
- The C probe helpers rely on creating and compiling/linking/running temporary `conftest` files with `$CC`, `$CPP`, `$CFLAGS`, `$CPPFLAGS`, `$LDFLAGS`, and `$LIBS`.
- Host-specific Libtool policy depends on canonical triplets from `config.sub`, compiler predefined macros, `/usr/bin/file` output, linker `-v`/`-V` output, and platform naming conventions for shared libraries/import libraries.

## Control Flow

- Startup first makes the shell environment predictable, finds the running script path, optionally re-execs with a better shell, defines portable shell functions, detects echo/link/mkdir behavior, and initializes package metadata and substitution lists.
- Argument parsing is a large `case` over every command-line option. Known options set global shell variables; unknown `--enable-*` or `--with-*` options are either recorded as warnings/errors or ignored depending on `--disable-option-checking`; invalid shell variable names and non-absolute directory arguments are fatal.
- If help or version was requested, the script prints the long or short help text and exits before running probes. Recursive help descends into configured subdirectories if any are listed.
- Autoconf helper functions are defined before the main checks. They all follow the same pattern: write `conftest`, run compile/preprocess/link/run commands through the current toolchain variables, log command/status/output to descriptor 5, set a cache/result variable, and clean temporary files.
- `config.log` setup records platform information and `PATH`, then establishes the cleanup trap. Site scripts and cache files are loaded before main tests, and cached precious variables are checked for incompatible changes.
- Main libatomic configuration first validates `--enable-version-specific-runtime-libs` and `--enable-generated-files-in-srcdir`, then locates auxiliary scripts and canonicalizes build/host/target. The comment explicitly notes GCC top-level `target` becomes this library's `host`.
- Automake setup finds install tools, validates the build environment timestamp behavior, computes program transform names, initializes `missing`/`install_sh`, finds `strip`, `mkdir -p`, `awk`, make include style, nested-variable support, and dependency tracking behavior.
- Multilib and installation-directory logic computes `multi_basedir`, schedules the `default-1` config command, processes `--with-toolexeclibdir`, and builds `toolexecdir`/`toolexeclibdir`.
- C compiler setup requires `CFLAGS` to be set, saves the original value, appends `-fno-link-libatomic` through `XCFLAGS`, then searches for `${host_alias}-gcc`, `gcc`, `${host_alias}-cc`, `cc`, and `cl.exe`. It verifies executable creation, executable suffix, object suffix, GNU-compiler status, `-g`, ISO C89 mode, `-c -o`, and executable run capability.
- Dependency tracking runs `depcomp` tests for both `CC` and `CCAS`, choosing `CCDEPMODE` and `CCASDEPMODE` and setting fast-dependency conditionals.
- Early Libtool configuration discovers `AR`, `NM`, `RANLIB`, `LD`, `SED`, `GREP`, `EGREP`, `FGREP`, `OBJDUMP`, `DUMPBIN`, and linker identity. It chooses command-line length limits, shell features, newline/space conversion commands, object reload commands, dependent-library recognition methods, C preprocessor command, and LTO archive plugin options.
- Darwin-specific Libtool branches detect `dsymutil`, `nmedit`, `lipo`, `otool`, `otool64`, `-single_module`, `-exported_symbols_list`, and `-force_load` support.
- Header checks establish `STDC_HEADERS` and `HAVE_*` macros for standard C headers and `dlfcn.h`.
- Libtool build-mode options are parsed after the core tool checks: `--enable-shared`, `--enable-static`, `--with-pic`, `--enable-fast-install`, and `--enable-libtool-lock`.
- The chunk ends while choosing compiler flags for PIC/static/linker-option passing. The visible logic covers GCC and non-GCC cases for many hosts and stops at `sysv4 | sysv4.2uw2* | sysv4.3*) lt_prog_compiler_pic='-KPIC'`.

## Risks and Edge Cases

- This file is generated by Autoconf/Automake/Libtool. Manual edits are likely to be overwritten by regenerating from `configure.ac` and macro inputs.
- The script executes site files and cache files with `. "$file"`, so configuration behavior can be changed by local `CONFIG_SITE`, prefix-level `config.site`, or stale/incompatible `config.cache`.
- `CFLAGS` is required to be non-empty in this GCC-specific configure flow. A normal standalone Autoconf expectation that unset `CFLAGS` defaults to `-g -O2` is intentionally rejected here.
- During configure, `CFLAGS` is temporarily augmented with `-fno-link-libatomic`; later chunks must restore or propagate this carefully. If this flag is unsupported by a non-GCC compiler, early compiler checks can fail.
- Cross-compilation state transitions through `maybe`, and run tests are skipped or treated differently when cross-compiling. Results such as `ac_fn_c_compute_int`, ANSI ctype checks, executable-run checks, and dependency behavior depend on accurate `--host` use.
- Many probes mutate the working directory with `conftest*`, `.libs`, `confinc`, `confmf`, `conftest.dir`, `libconftest.a`, and temporary archive files. The cleanup trap is broad but generated scripts can still be fragile under concurrent runs in the same build directory.
- Tool discovery warns but may still use unprefixed tools while cross-compiling. Incorrect `AR`, `NM`, `RANLIB`, `LD`, `STRIP`, `OBJDUMP`, or `file` can produce a libtool script for the wrong target.
- Several platform branches parse `/usr/bin/file`, linker version text, compiler stderr, and `--help` output. These checks are heuristic and can misclassify newer or vendor-modified toolchains.
- Libtool command fragments are stored as shell strings for later evaluation. Quoting and whitespace in paths are explicitly warned about, especially for Libtool and `pwd`.
- Archive plugin detection modifies `AR` and `RANLIB` by appending `--plugin` when supported. This is useful for LTO but fragile if wrapper tools accept `--help` yet reject plugin use in actual archive operations.
- The chunk boundary cuts off the Libtool PIC/static flag table. Any interpretation of final `lt_prog_compiler_pic`, shared-library build capability, or compiler/linker behavior must include the continuation after line 9091.

## Unresolved Cross-Chunk References

- Final output generation is outside this chunk: `config.status`, Makefile/config header substitution, libtool file emission, cache save, and final exit handling occur later.
- Many `ac_subst_vars` listed here are computed later, including architecture conditionals (`ARCH_*`), `HAVE_IFUNC_*`, symbol-versioning conditionals, `OPT_LDFLAGS`, `SECTION_LDFLAGS`, `SYSROOT_CFLAGS_FOR_TARGET`, `SIZES`, `config_path`, `tmake_file`, `libtool_VERSION`, `enable_aarch64_lse`, and GCC base-version helpers.
- User options advertised here but not handled in this range include `--enable-maintainer-mode`, `--enable-symvers`, `--disable-werror`, `--enable-cet`, `--enable-darwin-at-rpath`, and `--with-gcc-major-version-only`.
- The original `CFLAGS` restoration after `__libatomic_save_CFLAGS__` is not visible in this chunk.
- The Libtool compiler/PIC/static/linker flag case beginning near the end of the chunk continues after line 9091, so the final values of `lt_prog_compiler_pic`, `lt_prog_compiler_static`, `lt_prog_compiler_wl`, and shared-library capability are unresolved here.
- Later Libtool tests must still determine shared-library creation commands, hardcoding/rpath behavior, exported-symbol handling, library naming, dlopen policy, and relink/install commands.
- Later libatomic-specific checks must still determine atomic sizes, target architecture conditionals, ifunc support, assembler/source path selection, versioned shared-library policy, and final Makefile/header outputs.


### chunk_1683ae38d850_0002 lines 9092-17929

# Chunk Research: chunk_1683ae38d850_0002

Source path: `sources/gcc/libatomic/configure`  
Line range: 9092-17929

## Scope And Role

This chunk is a generated Autoconf shell-script section for GCC's `libatomic` runtime library. It begins inside libtool compiler-flag setup, covers most of libtool's shared-library and dynamic-linker platform matrix, then transitions into `libatomic`-specific configure tests for target threading, target fragments, integer modes, atomic builtin availability, endian and word size, pthreads, symbol visibility, ifuncs, linker feature detection, symbol versioning, warning/CET flags, architecture conditionals, and the beginning of generated `config.status`.

The code is not an API implementation in the C/C++ sense. Its public surface is the configure-time contract: command-line options, cache variables, generated `confdefs.h` macros, Automake conditionals, substituted Makefile variables, generated files, and `config.status` actions. The chunk is generated from `configure.ac`, libtool M4 macros, GCC configury macros, and target fragments such as `configure.tgt`.

## APIs And Visible Entry Points

Important configure options and user-visible switches handled or used in this range include:

- `--enable-maintainer-mode`, setting `USE_MAINTAINER_MODE`, `MAINTAINER_MODE_TRUE`, and `MAINTAINER_MODE_FALSE`.
- `--enable-darwin-at-rpath`, used by the Darwin libtool branch to choose `@rpath/$soname` versus `$rpath/$soname` install names.
- `--enable-symvers`, accepting `yes`, `no`, `gnu*`, and `sun`, and selecting GNU, Sun, or disabled shared-library symbol versioning.
- `--with-gnu-ld`, feeding linker selection and GNU ld capability checks.
- `--enable-werror`, appending `-Werror` to `XCFLAGS` for GCC unless explicitly disabled.
- `--enable-cet`, accepting `yes`, `no`, and `auto`, and conditionally appending `-fcf-protection -mshstk`.
- `--with-gcc-major-version-only`, selecting whether the GCC base version used in filesystem paths is the full version or just the major component.

Generated or externally consumed outputs in this chunk include:

- Libtool configuration command registration through `ac_config_commands="$ac_config_commands libtool"`.
- `gstdint.h` generation registration through `ac_config_commands="$ac_config_commands gstdint.h"`.
- `ac_config_files` entries for `Makefile`, `testsuite/Makefile`, and `testsuite/libatomic-site-extra.exp`.
- `confdefs.h` macros such as `STDC_HEADERS`, `STRING_WITH_STRINGS`, `IFUNC_RESOLVER_ARGS`, `HAVE_FENV_H`, `HAVE_INT1`, `HAVE_INT2`, `HAVE_INT4`, `HAVE_INT8`, `HAVE_INT16`, the `HAVE_ATOMIC_*` feature macros, `WORDS_BIGENDIAN`, `AC_APPLE_UNIVERSAL_BUILD`, `WORDSIZE`, `HAVE_ATTRIBUTE_VISIBILITY`, `HAVE_ATTRIBUTE_DLLEXPORT`, `HAVE_ATTRIBUTE_ALIAS`, `HAVE_IFUNC`, and `LIBAT_GNU_SYMBOL_VERSIONING`.
- Automake conditionals for `ENABLE_DARWIN_AT_RPATH`, `PARTIAL_VXWORKS`, `LIBAT_BUILD_ASNEEDED_SOLINK`, `LIBAT_BUILD_VERSIONED_SHLIB`, `LIBAT_BUILD_VERSIONED_SHLIB_GNU`, `LIBAT_BUILD_VERSIONED_SHLIB_SUN`, `HAVE_IFUNC`, `ARCH_AARCH64_LINUX`, `ARCH_ARM_LINUX`, `ARCH_LOONGARCH`, `ARCH_I386`, and `ARCH_X86_64`.
- Libtool substitution variables such as `archive_cmds`, `archive_expsym_cmds`, `module_cmds`, `hardcode_libdir_flag_spec`, `runpath_var`, `shlibpath_var`, `library_names_spec`, `soname_spec`, `postinstall_cmds`, `finish_cmds`, `striplib`, and `old_striplib`.

The generated `config.status` script begins in this chunk. Its visible entry points are the standard `config.status` options `--help`, `--version`, `--config`, `--quiet`, `--debug`, `--recheck`, `--file`, and `--header`, plus target tags for `auto-config.h`, `default-1`, `depfiles`, `libtool`, `gstdint.h`, `Makefile`, `testsuite/Makefile`, and `testsuite/libatomic-site-extra.exp`.

## Control Flow

The opening section validates libtool compiler flags. It tests the PIC flag by compiling a small source with the candidate `lt_prog_compiler_pic`, compares warnings against known compiler boilerplate, and disables shared-library building if the PIC flag fails. It similarly tests the static-link flag by temporarily extending `LDFLAGS`, then verifies support for `-c -o` object output. If `-c -o` is unavailable and locks are needed, it tests hard-link locking and warns that parallel make may be unsafe.

The main libtool linker block initializes shared-library policy variables, decides whether to use GNU ld's interface, and fills `archive_cmds`, export-symbol commands, runtime path flags, hardcode behavior, old-archive derivation, and platform-specific library naming. The GNU ld branch handles ELF-like systems, Cygwin/MinGW, Darwin, AIX, Solaris, HP-UX, IRIX, OpenBSD, OS/2, and many SysV variants. The non-GNU linker branch provides native platform recipes for AIX, Darwin, FreeBSD, HP-UX, IRIX, Solaris, SunOS, SysV, and others. The result controls `ld_shlibs` and may set `can_build_shared=no`.

After linker command selection, the script decides whether `-lc` must be explicitly added when building shared libraries. For GCC-driven single-command archive recipes, it compiles a test object, runs the archive command with verbose flags, and greps the output for an implicit `-lc`.

Dynamic linker characteristics are then selected. For GCC, the script derives system library search paths from `-print-search-dirs` and `-print-multi-os-directory`, normalizes and deduplicates them, and then assigns per-OS `version_type`, `library_names_spec`, `soname_spec`, shared-library extension, runtime loader name, library path variables, install commands, and default dynamic search paths. Linux-like hosts also test whether `LD_LIBRARY_PATH` overrides `RUNPATH` by linking a test program with an rpath and checking `objdump -p`.

The hardcode strategy is computed from available rpath/runpath mechanisms. It chooses `relink`, `immediate`, or `unsupported`, and uses that to adjust `enable_fast_install`. Optional `dlopen` support is probed by platform: BeOS, Windows-like hosts, Cygwin, Darwin, HP-style `shl_load`, normal `dlopen`, `-ldl`, `-lsvld`, and `dld_link`. If `dlopen` is available, it can compile and run test programs that call `dlopen(0, ...)` and `dlsym` on `fnord` or `_fnord`, including a second static-link test when supported.

The libtool section finishes by selecting library stripping commands, reporting whether shared and static libraries will be built, applying AIX namespace rules, restoring the C compiler variables saved before libtool tag setup, and registering the `libtool` config command. Windows-like hosts get `lt_host_flags` for `-no-undefined` and an installation bindir.

The `libatomic` section starts with maintainer-mode and Darwin-at-rpath conditionals, records `libtool_VERSION=3:0:2`, and reads the GCC thread model from `$CC -v`. On AArch64 targets it tests support for `-march=armv8-a+lse` and records `enable_aarch64_lse`. It sources `${srcdir}/configure.tgt`, errors on `UNSUPPORTED`, and sets a partial VxWorks conditional. It writes the target-provided `IFUNC_RESOLVER_ARGS` macro and resets `CFLAGS` to disable fallback `__sync` library calls via `-fno-sync-libcalls`.

Header and integer-type checks follow. The script verifies ANSI C headers, whether `string.h` and `strings.h` can coexist, and which header should back generated `gstdint.h`. If standard integer headers are incomplete, it computes sizes of `void *`, `long`, `int`, `short`, and `char`, then derives fallback equivalents for `int8_t`, `int16_t`, `int32_t`, `int64_t`, and `intptr_t`.

For libatomic's implementation matrix, the script first tests GCC integer modes `QI`, `HI`, `SI`, `DI`, and `TI`, defining `HAVE_INT{1,2,4,8,16}` and appending supported byte sizes to `SIZES`. It then decides whether atomic builtin tests should link or only inspect assembly: link tests are used when linking is available and the host is Linux, uClinux, kFreeBSD GNU, or GNU. For each size 1, 2, 4, 8, and 16, it probes `__atomic_load_n` and `__atomic_store_n`, `__atomic_test_and_set`, `__atomic_exchange_n`, `__atomic_compare_exchange_n`, `__atomic_fetch_add` plus `__atomic_add_fetch`, and the wider fetch-op group covering add, sub, and, nand, xor, and or. Non-link tests compile `-O0 -S` and fail the feature if unresolved `__atomic_` calls remain in assembly.

The script determines endianness using several fallbacks: Apple universal-compiler architecture flags, `sys/param.h` byte-order macros, Solaris-style `<limits.h>` macros, object-file string probing for cross compiles, or a runtime union test for native builds. It defines `WORDS_BIGENDIAN` for big-endian targets, `AC_APPLE_UNIVERSAL_BUILD` for universal builds, and errors if endianness remains unknown. It also computes `WORDSIZE` from GCC's `mode(word)`.

Threading and export checks come next. If `config_path` includes `posix`, it first tries to compile and link a pthread program with `-pthread`, then falls back to `-lpthread`, and errors if neither works. It probes hidden visibility, `dllexport`, symbol aliases, and, when `try_ifunc=yes`, the `ifunc` attribute. Results become both preprocessor macros and Automake conditionals.

The linker feature section locates `ld`, determines whether it is GNU ld, detects gold, mold, and Wild linkers, extracts an encoded version number, detects `--as-needed`, and sets `OPT_LDFLAGS=-Wl,-O1` for GNU ld. There is a dormant `--gc-sections` test gated by `with_gnu_ld=notbroken`, so it normally does not run when `with_gnu_ld=yes`. Symbol versioning is then normalized from `yes` to `gnu`, `sun`, or `no` based on shared-library builds, linker type, Solaris target OS, shared `libgcc_s`, and GNU ld minimum version `21400`.

The tail writes and updates the configure cache, handles warning and CET flags, filters `tmake_file` entries to files that exist under `config/`, sets architecture conditionals from `ARCH`, `config_path`, and `WORDSIZE`, computes the GCC base version filter, records generated config files, writes the cache again, validates required Automake conditionals, and starts creating `config.status`. The `config.status` body initializes portable shell helpers, records configuration metadata, handles command-line options and recheck mode, writes init commands, serializes libtool and `gstdint.h` state into quoted shell variables, maps target tags to files/commands, creates temporary directories, and starts the file/header generation machinery. The chunk ends while `config.status` is still writing the `CONFIG_HEADER` handling logic.

## State And Data

This chunk mutates a large configure-time state surface:

- Libtool build capability state: `lt_prog_compiler_pic`, `lt_prog_compiler_static`, `lt_prog_compiler_wl`, `lt_cv_prog_compiler_pic_works`, `lt_cv_prog_compiler_static_works`, `lt_cv_prog_compiler_c_o`, `need_locks`, `can_build_shared`, `ld_shlibs`, `enable_shared`, `enable_static`, and `enable_fast_install`.
- Libtool linker recipes and policies: `archive_cmds`, `archive_expsym_cmds`, `module_cmds`, `module_expsym_cmds`, `archive_cmds_need_lc`, `allow_undefined_flag`, `no_undefined_flag`, `whole_archive_flag_spec`, `hardcode_*`, `runpath_var`, `shlibpath_var`, `library_names_spec`, `soname_spec`, `version_type`, `postinstall_cmds`, `finish_cmds`, `sys_lib_search_path_spec`, and `sys_lib_dlsearch_path_spec`.
- Cache variables: many `lt_cv_*`, `ac_cv_*`, `gcc_cv_*`, and `libat_cv_*` entries are read and written, including header checks, linker checks, atomic builtin probes, integer sizes, endian status, and attribute support.
- Compiler/linker flags: `CFLAGS`, `CPPFLAGS`, `LDFLAGS`, `LIBS`, `XCFLAGS`, `XPCFLAGS`, `SECTION_LDFLAGS`, `OPT_LDFLAGS`, `CET_FLAGS`, and temporary saved copies such as `save_CFLAGS`, `save_LDFLAGS`, and `save_LIBS`.
- Target-derived state from `configure.tgt`: `ARCH`, `config_path`, `tmake_file`, `try_ifunc`, `IFUNC_RESOLVER_ARGS`, `UNSUPPORTED`, `partial_libatomic`, and related target fragment choices.
- Generated feature state: `SIZES`, `acx_cv_header_stdint`, fallback integer type names, `target_thread_file`, `enable_aarch64_lse`, `enable_symvers`, `libat_shared_libgcc`, `libat_ld_asneeded`, and architecture conditionals.
- Output generation state: `ac_config_commands`, `ac_config_files`, `CONFIG_STATUS`, `CONFIG_FILES`, `CONFIG_HEADERS`, `CONFIG_COMMANDS`, `confdefs.h`, `confcache`, substitution variables, and temporary `config.status` helper scripts.

Temporary build artifacts are repeatedly created and removed as `conftest.$ac_ext`, `conftest.$ac_objext`, `conftest$ac_exeext`, `conftest.err`, `conftest.s`, `conftest.so`, `conftest.c`, `conftest.exp`, and subdirectories such as `conftest/out`.

## Dependencies

The chunk depends on Autoconf shell helpers and variables defined earlier in `configure`, including `$as_echo`, `$as_echo_n`, `as_fn_error`, `as_fn_append`, `as_fn_c_try_compile`, `as_fn_c_try_link`, `as_fn_c_try_run`, `as_fn_c_compute_int`, `ac_fn_c_check_func`, `ac_fn_c_check_type`, `ac_fn_c_check_header_mongrel`, compiler command templates, source and build directory variables, host/build/target canonical triplets, and cache-file handling.

It depends on standard toolchain programs and tool variables: `$CC`, `$CPP`, `$LD`, `$NM`, `$AR`, `$RANLIB`, `$STRIP`, `$OBJDUMP`, `$SED`, `$GREP`, `$EGREP`, `$AWK`, `$SHELL`, `dump`, `strings`, `sort`, `uniq`, `diff`, `grep`, `sed`, `awk`, `tr`, `expr`, `basename`, `dirname`, `mktemp`, `mkdir`, `mv`, `rm`, and platform tools such as Darwin `dsymutil` or AIX `dump` when relevant.

It also depends on generated or repository-local inputs outside this chunk:

- `${srcdir}/configure.tgt`, which supplies libatomic target configuration.
- `config/$f` target makefile fragments named by `tmake_file`.
- Template files for `Makefile`, `testsuite/Makefile`, `testsuite/libatomic-site-extra.exp`, `auto-config.h`, libtool, and `gstdint.h`.
- Compiler support for GCC extensions used in probes, including `__attribute__((mode(...)))`, `__attribute__((visibility))`, `__attribute__((dllexport))`, `__attribute__((alias))`, `__attribute__((ifunc))`, inline `asm`, and `__atomic_*` builtins.
- Platform headers and libraries such as `stdlib.h`, `stdarg.h`, `string.h`, `float.h`, `strings.h`, `stdint.h`, `inttypes.h`, `sys/types.h`, `sys/inttypes.h`, `fenv.h`, `pthread.h`, `dlfcn.h`, `libdl`, `libdld`, `libsvld`, `pthread`, and `libgcc_s`.

## Risks And Edge Cases

- The chunk starts midstream after earlier libtool compiler-flag initialization. Variables such as `lt_prog_compiler_pic`, `lt_prog_compiler_static`, `lt_simple_compile_test_code`, `compiler`, `pic_mode`, `enable_shared`, and `need_locks` are assumed to be correctly initialized before line 9092.
- Many tests distinguish real compiler errors from ignorable boilerplate by comparing stderr against saved boilerplate output. Toolchains that emit localized, reordered, or extra diagnostics can cause false negatives.
- The `-c -o` support test appears twice in the visible range using the same cache variable. This is generated libtool redundancy, but changes to one copy without regenerating from M4 would be fragile.
- Platform-specific linker recipes are dense and shell-quoted. Small quoting changes can alter commands that are later double-evaluated by libtool or `config.status`.
- Several decisions are intentionally conservative for cross builds. `dlopen` self-tests return `cross`, endian detection falls back to object-file string scanning, and some runtime tests assume success or skip execution.
- The atomic builtin probes have two different semantics. Link tests detect whether the operation can be fully satisfied without unresolved helper calls on selected hosts; assembly tests infer the same by grepping for `__atomic_`. Compiler output changes, LTO-like behavior, or assembler naming differences could affect the result.
- `CFLAGS` is repeatedly replaced, not just appended, during probes. Most blocks restore it, but any early error or generated-code edit could leak temporary flags into later feature tests.
- Pthread detection is only performed when `config_path` contains `posix`. Targets that need pthreads but do not mark that path correctly may configure without the expected thread library flags.
- Symbol versioning depends on shared `libgcc_s`, linker flavor, target OS, and parsed linker version. The version parser is heuristic and special-cases gold, mold, and Wild as GNU-style-capable even when the numeric version path may not apply.
- The `--gc-sections` block is gated by `with_gnu_ld=notbroken`, while normal GNU ld detection sets `yes`; this suggests a deliberately disabled or historical test. Treat it as inactive unless earlier chunks show a nonstandard value assignment.
- CET support is limited to i386 and x86_64 Linux host triplets and requires compiler/assembler acceptance of `setssbsy`. Non-Linux CET-capable targets are disabled here.
- The generated `config.status` creation starts here and continues past line 17929. Any analysis of final file emission, depfile generation, libtool command execution, and `gstdint.h` generation requires later chunks.

## Unresolved Cross-Chunk References

- Earlier chunks define the initial Autoconf runtime, option parsing, canonical host/build/target variables, compiler discovery, dependency tracking, libtool setup before the PIC/static checks, and the saved `__libatomic_save_CFLAGS__`.
- The beginning of the libtool compiler and linker setup is before this range, including how `compiler`, `$GCC`, `$LD`, `lt_prog_compiler_pic`, `lt_prog_compiler_static`, `lt_simple_compile_test_code`, and platform defaults are selected.
- The source M4 macros behind this generated script are not visible here. Behavioral edits should normally be made in `configure.ac`, `acinclude.m4`, libtool macro inputs, or GCC configury macros, then regenerated.
- `${srcdir}/configure.tgt` is sourced in this chunk but not shown. It is required to explain `ARCH`, `config_path`, `tmake_file`, `try_ifunc`, `IFUNC_RESOLVER_ARGS`, `partial_libatomic`, and unsupported target decisions.
- Later chunks are needed for the rest of generated `config.status`, including completion of `CONFIG_HEADER` handling, command execution for `libtool` and `gstdint.h`, depfile handling, final output status, and cleanup.
- The final per-file merged research report for `sources/gcc/libatomic/configure` must combine this chunk with adjacent chunks to describe the full configure script lifecycle from startup through final `config.status` execution.


### chunk_8bff64f0ae54_0003 lines 17930-19138

# Chunk Research: chunk_8bff64f0ae54_0003

Source path: `sources/gcc/libatomic/configure`
Line range: 17930-19138

## Scope

This chunk covers the final generated output phase of `configure`/`config.status` for `libatomic`. It finishes config header generation, runs configured command hooks for multilib, dependency files, libtool script creation, and `gstdint.h` generation, exits the generated `config.status` body, then optionally invokes `$CONFIG_STATUS` from the outer `configure` script.

## APIs and Generated Artifacts

- `config.h`-style headers are produced from `$ac_file_inputs` by evaluating `$AWK -f "$ac_tmp/defines.awk"`, writing either to `$ac_tmp/config.h` and moving it over `$ac_file`, or to stdout when `$ac_file` is `-`.
- Automake stamp files are written as `stamp-hN` beside each configured header. The `N` value is computed from `$config_headers` order.
- Multilib support is injected only when `Makefile` is in `$CONFIG_FILES`, by sourcing `${multi_basedir}/config-ml.in` with `ac_file=Makefile`.
- Dependency placeholder files are created for Automake Makefiles when `AMDEP_TRUE` indicates dependency tracking is enabled.
- The `libtool` output command writes `${ofile}T`, then atomically moves or copies it to `$ofile`, and marks it executable.
- The `gstdint.h` output command writes `tmp-stdint.h` and replaces `gstdint.h` only when contents differ.
- The outer configure tail invokes `$SHELL $CONFIG_STATUS $ac_config_status_args` unless `no_create=yes`.

## Control Flow

- Lines 17930-17945 complete an active config-header branch by generating the header, comparing it to the existing output, and replacing only if changed.
- Lines 17946-17980 compute the Automake header stamp index and write the stamp file.
- Lines 17988-19102 dispatch generated command bodies via `case $ac_file$ac_mode in`.
- `default-1:C` checks whether `Makefile` was configured and, if so, sources multilib setup.
- `depfiles:C` is guarded by `test x"$AMDEP_TRUE" != x"" || { ... }`, so the body runs only when `AMDEP_TRUE` is empty. It iterates over `$CONFIG_FILES`, filters to Automake-generated Makefiles, extracts `DEPDIR`, `am__include`, and `am__quote`, expands included dependency file names, creates missing directories, and writes dummy dependency files.
- `libtool:C` creates the generated libtool shell script. It writes a large config variable block, appends selected compatibility functions based on `$host_os`, `$xsi_shell`, and `$lt_shell_append`, appends generated functions from `$ltmain`, then installs the completed script.
- `gstdint.h:C` generates a portable fallback stdint-like header based on configure-discovered type/header variables.
- Lines 19103-19106 close the generated `config.status` loop and exit it with success.
- Lines 19110-19138 handle write-failure detection, run `config.status` from `configure`, restore logging fd 5, propagate failure, and warn about unrecognized options.

## State and Data Dependencies

- Header generation depends on `$ac_file`, `$ac_file_inputs`, `$ac_tmp`, `$AWK`, `$configure_input`, and helper functions such as `as_fn_error`.
- Stamp generation depends on `$config_headers`, `_am_arg`, `_am_stamp_count`, `$as_dirname`, `$as_expr`, `$as_echo`, and `sed`.
- Depfile generation depends on `$AMDEP_TRUE`, `$CONFIG_FILES`, Makefile content, `DEPDIR`, `am__include`, `am__quote`, `as_fn_mkdir_p`, and dirname helper fallbacks.
- Libtool generation depends heavily on prior configure probes and substitutions: `$ofile`, `$SHELL`, `$PACKAGE`, `$TIMESTAMP`, `$VERSION`, host/build triplets, tool paths, linker/compiler capability variables, archive/link command fragments, hardcode/rpath behavior, dlopen support, and `$ac_aux_dir/ltmain.sh`.
- Shell capability branches depend on `$ZSH_VERSION`, `$xsi_shell`, and `$lt_shell_append`.
- `gstdint.h` generation depends on compiler identity (`$GCC`, `$CC`) and type/header probe variables including `$acx_cv_header_stdint`, `$acx_cv_type_int8_t`, `$acx_cv_type_int16_t`, `$acx_cv_type_int32_t`, `$ac_cv_type_u_int32_t`, `$ac_cv_type_uint64_t`, `$ac_cv_type_u_int64_t`, `$acx_cv_type_int64_t`, `$ac_cv_type_uintptr_t`, `$acx_cv_type_intptr_t`, `$ac_cv_type_int_least32_t`, `$ac_cv_type_int_fast32_t`, and `$ac_cv_type_uintmax_t`.
- The final invocation depends on `$no_create`, `$silent`, `$CONFIG_STATUS`, `$ac_write_fail`, `$ac_unrecognized_opts`, and `$enable_option_checking`.

## Dependency Details

- External tools used in this chunk include `diff`, `rm`, `mv`, `expr`, `sed`, `grep`, `echo`, `cmp`, `cp`, `chmod`, and the configured shell.
- `ltmain.sh` is treated as an input template. The first `sed` copies content up to `# Generated shell functions inserted here`; the second copies from that marker to end, with locally generated compatibility functions inserted between those pieces.
- The generated libtool script embeds many command fragments as variable assignments. These fragments are expected to be shell-safe values prepared by earlier configure/libtool macro code.
- The generated `gstdint.h` relies on system headers first, then emits fallback typedefs guarded by common platform macros such as `_INT8_T`, `_UINT32_T`, `__int8_t_defined`, and `__uint64_t_defined`.

## Risks and Edge Cases

- Many values are emitted into shell scripts or headers via unquoted here-doc expansion. Correctness relies on earlier configure code escaping command fragments and type names appropriately.
- The depfile branch parses Makefiles with `sed` and shell word splitting. Unusual dependency file names containing whitespace or shell metacharacters would be fragile.
- Header replacement uses `diff`/`cmp` to avoid unnecessary rewrites, which is good for rebuild stability, but failures in temp file creation or moves abort through `as_fn_error`.
- The `libtool` generation path has a fallback from `mv` to `cp`; if both fail, the surrounding command substitution only reports through shell exit behavior, not a detailed `as_fn_error` message in this slice.
- `gstdint.h` fallback typedef guards use `#ifndef uint8_t`-style checks even though typedef names are not preprocessor macros. This matches old GCC generated-header practice but can still be brittle on unusual systems with partial typedef availability.
- The 64-bit fallback chooses `long long`, GNU `__extension__`, or vendor `__int64` based on preprocessor macros. Strict or old compilers outside these cases may get no `int64_t` fallback.
- The final `config.status` invocation temporarily redirects fd 5 to `/dev/null` to avoid DOS logging conflicts. Any diagnostics during that period depend on `config.status`'s own redirection.

## Unresolved Cross-Chunk References

- The opening header-generation block begins before line 17930; the start of the surrounding `case` arm and setup of `$ac_file_inputs`, `$ac_tmp/defines.awk`, and `$configure_input` are outside this chunk.
- Definitions and validation for `as_fn_error`, `as_fn_mkdir_p`, `as_fn_exit`, `$as_dirname`, `$as_expr`, and `$as_echo` are outside this chunk.
- The source and escaping of the numerous `lt_*`, linker, compiler, and platform variables embedded into the libtool script are outside this chunk.
- The configure tests that populate all `acx_cv_*` and `ac_cv_type_*` variables used for `gstdint.h` generation are outside this chunk.
- The contents and expected marker structure of `$ac_aux_dir/ltmain.sh` are external to this chunk.
- The broader generated `config.status` loop over `ac_tag`, including how `$ac_file`, `$ac_mode`, `$CONFIG_FILES`, and `$config_headers` are populated, begins before this line range.

