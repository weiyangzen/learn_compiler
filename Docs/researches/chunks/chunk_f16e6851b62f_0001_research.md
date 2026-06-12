# Chunk Research: chunk_f16e6851b62f_0001

Source path: `sources/gcc/libgcobol/configure`  
Line range: 1-9115

## Scope and Role

This chunk is the opening half of a generated GNU Autoconf 2.69 `configure` script for the `libgcobol` package. It establishes shell portability, parses user options, defines reusable Autoconf probe helpers, validates the source/build environment, detects the C compiler and basic system headers, and begins Libtool setup for C archives/shared-library support. The chunk ends mid-probe at the start of Libtool's C compiler tag logic, while checking whether the compiler supports `-fno-rtti -fno-exceptions`.

Most logic is generated infrastructure rather than hand-written libgcobol runtime code. The libgcobol-specific signals visible here are package identity, exposed configure options, output substitution variables, early `--enable-libgcobol` handling, and prepared probes for headers/functions used later in the file.

## APIs and Entry Points

The script itself is the top-level command-line API. It accepts standard Autoconf options such as `--help`, `--version`, `--prefix`, `--srcdir`, `--build`, `--host`, `--target`, cache/site options, program-transform options, installation directories, and variable assignments such as `CC=...`, `CFLAGS=...`, `CPPFLAGS=...`, `LDFLAGS=...`, `LIBS=...`.

Package-specific or build-system options advertised or registered in this chunk include:

- `--enable-libgcobol`, captured into `enable_libgcobol` and reported, but not converted into `BUILD_LIBGCOBOL_TRUE/FALSE` in this chunk.
- `--enable-version-specific-runtime-libs`, parsed into `version_specific_libs` with default `no`.
- `--enable-multilib`, defaulting to `yes`.
- `--enable-maintainer-mode`, affecting `MAINTAINER_MODE_TRUE`, `MAINTAINER_MODE_FALSE`, and `MAINT`.
- `--enable-silent-rules`, controlling `AM_DEFAULT_VERBOSITY`, `AM_V`, and `AM_DEFAULT_V`.
- `--enable-dependency-tracking`, controlling Automake dependency variables such as `AMDEP_TRUE/FALSE`, `am_depcomp`, and `CCDEPMODE`.
- Libtool options `--enable-shared`, `--enable-static`, `--with-pic`, `--enable-fast-install`, `--with-gnu-ld`, and `--enable-libtool-lock`.
- Later-file options are registered but not implemented in this chunk: `--with-toolexeclibdir`, `--disable-rpath`, `--with-libiconv-*`, `--with-target-libxml2*`, `--enable-libquadmath`, and `--with-gcc-major-version-only`.

Reusable shell/helper APIs defined in this chunk:

- `as_fn_unset`, `as_fn_set_status`, `as_fn_exit`, `as_fn_mkdir_p`, `as_fn_executable_p`, `as_fn_append`, `as_fn_arith`, and `as_fn_error` implement portable shell primitives used throughout the generated script.
- C probe helpers: `ac_fn_c_try_compile`, `ac_fn_c_try_cpp`, `ac_fn_c_check_header_mongrel`, `ac_fn_c_try_run`, `ac_fn_c_check_header_compile`, `ac_fn_c_try_link`, and `ac_fn_c_check_func`.
- C++ probe helpers: `ac_fn_cxx_try_compile`, `ac_fn_cxx_try_cpp`, `ac_fn_cxx_try_link`, `ac_fn_cxx_try_run`, `ac_fn_cxx_check_header_mongrel`, `ac_fn_cxx_compute_int`, `ac_fn_cxx_check_header_compile`, `ac_fn_cxx_check_decl`, `ac_fn_cxx_check_func`, and `ac_fn_cxx_check_member`.
- Libtool-local helpers: `func_fallback_echo` and `func_echo_all`.

## Control Flow

Startup first forces Bourne-compatible behavior, chooses safe echo/printf behavior, determines `PATH_SEPARATOR`, sanitizes `IFS`, finds the running script path, unsets environment variables known to interfere with shell execution, sets locale variables to `C`, and optionally re-executes under a better `CONFIG_SHELL`. If no usable shell exists, it exits early with a diagnostic.

Autoconf then defines portable shell functions and discovers basic shell utilities such as `expr`, `basename`, `dirname`, symlink support, and `mkdir -p`. It records package identity (`PACKAGE_TARNAME=libgcobol`) and large substitution/option lists that drive later `config.status` output.

The command-line parser walks every argument, supports abbreviated long options, handles `--enable-*` and `--with-*` by mapping them to shell variables, records unrecognized options unless option checking is disabled, and supports `VAR=value` assignments. After parsing, it validates absolute directory options and establishes early `build`, `host`, and `target` aliases. Help/version paths print generated usage text and exit before running probes.

The main body installs traps that dump configuration state to `config.log`, initializes `confdefs.h`, loads `CONFIG_SITE` and cache files, appends planned header/function checks for later use, validates that precious cached variables have not changed, and locates GCC auxiliary scripts (`install-sh`, `config.guess`, `config.sub`).

Canonical system detection uses `config.guess` and `config.sub` to derive `build`, `host`, and `target`, then splits those triplets into CPU/vendor/OS variables. Multilib state and `cross_compiling` are adjusted before Automake probes run.

Automake setup validates install tools, source-tree sanity, timestamps, nested make variables, dependency include style, `cygpath`, `missing`, tar helpers, and whether `rm -f` can run with no operands. It then parses `--enable-libgcobol` and `--enable-version-specific-runtime-libs`, saves `ORIGINAL_LD_FOR_MULTILIBS`, and configures dependency tracking.

Compiler setup searches for a C compiler using target-prefixed names first (`${host_alias}-gcc`, `${host_alias}-cc`) and then unprefixed `gcc`, `cc`, and `cl.exe`. It verifies compile/link/run behavior, derives `EXEEXT` and `OBJEXT`, detects GNU C behavior, dependency mode, C preprocessor command, `grep`/`egrep` capability, ANSI C headers, core POSIX/ANSI headers, Minix/extension macros, and archiver/nm/ranlib tools.

Libtool setup begins around line 5616. It warns about whitespace in the build path, records Libtool version metadata, chooses robust `ECHO`/`SED`/`FGREP`, locates `ld`, determines whether it is GNU ld, locates BSD-compatible `nm` or MS `dumpbin`, checks name-lister output format, computes command-line length limits, chooses shell/list transformation helpers, sets reload commands, locates `objdump`, determines dependency-library recognition rules by `host_os`, detects Clang/LTO archive plugin options, and wraps `AR`/`RANLIB` with `--plugin` when supported.

The chunk continues with static archive commands, symbol extraction pipeline validation, libtool locking, ABI-specific linker flag adjustment for HP-UX/IRIX/Linux/Solaris/SCO, Darwin tool and linker feature checks, `dlfcn.h` detection, Libtool shared/static/PIC/fast-install option defaults, object directory selection, and initial C tag setup. It ends before the C tag's platform-specific PIC, shared library, hardcode, and archive command tables are completed.

## State and Outputs

Key persistent or cross-section variables initialized or mutated in this chunk include:

- Package and output identity: `PACKAGE_NAME`, `PACKAGE_TARNAME`, `PACKAGE_VERSION`, `PACKAGE`, `VERSION`, `ac_config_headers=config.h`, `ac_config_commands` containing at least `default-1` and `depfiles`.
- Configuration paths and triplets: `srcdir`, `ac_aux_dir`, `build`, `host`, `target`, `build_cpu/vendor/os`, `host_cpu/vendor/os`, `target_cpu/vendor/os`, `build_noncanonical`, `host_noncanonical`, `target_noncanonical`, `multi_basedir`.
- Compiler and toolchain state: `CC`, `CFLAGS`, `CPP`, `CPPFLAGS`, `LDFLAGS`, `LIBS`, `EXEEXT`, `OBJEXT`, `GCC`, `gcc_no_link`, `cross_compiling`, `CCDEPMODE`, `AR`, `AR_FLAGS`, `NM`, `RANLIB`, `STRIP`, `LD`, `OBJDUMP`, `DUMPBIN`, `LLVM_CONFIG`.
- Automake state: `INSTALL`, `INSTALL_PROGRAM`, `INSTALL_SCRIPT`, `INSTALL_DATA`, `MKDIR_P`, `AWK`, `SET_MAKE`, `AM_DEFAULT_VERBOSITY`, `AM_V`, `AM_DEFAULT_V`, `DEPDIR`, `AMDEP_TRUE/FALSE`, `am__fastdepCC_TRUE/FALSE`.
- Libtool state: `LIBTOOL`, `LIBTOOL_DEPS`, `ltmain`, `macro_version`, `macro_revision`, `lt_cv_prog_gnu_ld`, `lt_cv_deplibs_check_method`, `deplibs_check_method`, `file_magic_cmd`, `plugin_option`, `old_archive_cmds`, `old_postinstall_cmds`, `lt_cv_sys_global_symbol_pipe`, `lt_cv_sys_global_symbol_to_cdecl`, `enable_shared`, `enable_static`, `pic_mode`, `enable_fast_install`, `objdir`, `can_build_shared`, `libext`.
- Generated preprocessor defines added to `confdefs.h`: package defines, `STDC_HEADERS`, per-header `HAVE_*` macros for detected basic headers, Minix/extension macros, `HAVE_DLFCN_H`, and `LT_OBJDIR`.

The chunk creates and removes many temporary files and directories: `conftest.*`, `confdefs.h`, `confinc`, `confmf`, `conftest.dir`, `.tst`, `.libs`, `conftest.make`, temporary archives/libraries, and Libtool test objects. These are build-directory side effects of configure probing.

## Dependencies

External scripts required in or before this chunk:

- `install-sh`, `install.sh`, or `shtool` in `srcdir`, `srcdir/..`, or `srcdir/../..`.
- `config.guess` and `config.sub` under the selected auxiliary directory.
- `depcomp`, `missing`, and `ltmain.sh` under the auxiliary directory for Automake/Libtool behavior.

External programs probed or used include POSIX shell, `sed`, `grep`, `egrep`, `fgrep`, `awk`, `make`, `rm`, `mkdir`, `ln`, `expr`, `basename`, `dirname`, `hostname` or `uname`, C compiler/preprocessor/linker, `ar`, `nm`, `ranlib`, `strip`, `ld`, `objdump`, optional `dumpbin`, optional `llvm-config`, optional Darwin tools (`dsymutil`, `nmedit`, `lipo`, `otool`, `otool64`), and optional `file`.

The chunk depends heavily on `host_os`, `host_cpu`, `host_vendor`, `build_os`, `GCC`, `ac_tool_prefix`, and user-supplied environment variables to select tool names and platform-specific code paths.

## Risks and Edge Cases

The file is generated; direct edits to this script are fragile because regeneration from Autoconf/Automake/Libtool inputs can overwrite them. Behavioral changes should usually be made in the corresponding `configure.ac`/M4 inputs, but those are outside this chunk.

`enable_libgcobol` is accepted and echoed without defaulting or validation in this chunk. The actual build/no-build decision is unresolved here and must be checked in a later chunk where `BUILD_LIBGCOBOL_TRUE/FALSE` is assigned.

The script deliberately aborts for several environment issues: inadequate shell, missing source marker `Makefile.am`, missing auxiliary scripts, invalid canonical triplets, changed precious cache variables, unsafe source/build paths, broken `rm`, no acceptable C compiler, failed C preprocessor sanity check, inability to link/run when not cross-compiling, and missing required `ar` in LTO plugin sections.

Cross-compilation changes probe behavior. Some run tests are skipped or transformed into compile-time checks; when linking is unavailable, `gcc_no_link=yes` makes later link-dependent function checks fatal. This is particularly relevant because C++ and libgcobol-specific probes occur after this chunk.

Tool detection uses repeated `PATH` searches and accepts unprefixed host tools with warnings when cross-compiling. That can produce mixed toolchains if `ac_tool_prefix` tools are incomplete.

Several tests generate and execute local binaries or link shared libraries. Build directories with whitespace are warned as problematic for Libtool, and unsafe characters in `pwd` or `srcdir` are rejected.

Libtool dependency recognition and symbol extraction are platform-pattern-heavy. Unknown or misdetected `host_os`, nonstandard `nm` output, or broken `file`/`objdump` behavior can cause shared library dependency handling or symbol preloading to degrade.

The chunk ends inside a conditional/probe block. Any research of final Libtool behavior must continue with the next chunk before concluding PIC flags, archive command generation, shared library rules, hardcode policy, or C tag completion.

## Unresolved Cross-Chunk References

The output substitution list includes many variables not assigned in this chunk, including `BUILD_LIBGCOBOL_TRUE/FALSE`, `LIBGCOBOL_VERSION`, `extra_ldflags_libgcobol`, `LIBXML2_CPPFLAGS`, `LIBXML2_LIBS`, `LIBQUADSPEC`, `LIBQUADLIB`, `LIBQUADLIB_DEP`, `LIBQUADINCLUDE`, `USE_IEC_60559`, `get_gcc_base_ver`, and `SPEC_LIBGCOBOL_DEPS`. Their actual values and decisions are later-file responsibilities.

Registered but unresolved option handlers include `--with-toolexeclibdir`, `--disable-rpath`, libiconv options, target libxml2 options, `--enable-libquadmath`, and `--with-gcc-major-version-only`.

The header/function lists appended at lines 2857-2872 are not consumed in this chunk. Later chunks must determine how `floatingpoint.h`, `ieeefp.h`, `fenv.h`, `fptrap.h`, `complex.h`, `errno.h`, `getprogname`, `random_r`, `strfrom*`, and `strtof128` influence `config.h` and libgcobol build logic.

The C++ compiler is not selected in this chunk despite C++ probe helper definitions. Later chunks must cover `CXX`, `CXXCPP`, C++ dependency mode, C++ Libtool tag setup, and all libgcobol-specific C++ feature probes.

Libtool C tag setup is incomplete at the line-range boundary. The next chunk must resolve `lt_cv_prog_compiler_rtti_exceptions`, `lt_prog_compiler_pic`, shared/static archive commands, hardcode behavior, runtime library path decisions, and final libtool script generation inputs.
