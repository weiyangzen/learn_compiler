# Chunk Research: chunk_55dc1a9a0484_0001

Source path: `sources/libtool/m4/libtool.m4`
Line range: 1-7198

## Scope

This chunk covers the opening 7,198 lines of GNU Libtool's Autoconf macro file. It defines the public `LT_INIT`, `LT_OUTPUT`, `LT_LANG`, `LT_PATH_LD`, `LT_PATH_NM`, `LT_CMD_MAX_LEN`, `LT_SYS_DLOPEN_SELF`, and `LT_LIB_M` macros, plus most of the internal `_LT_*` support macros used to discover compiler, linker, dynamic-loader, archive, symbol, PIC, and shared-library behavior.

The range includes the complete C language libtool configuration path (`_LT_LANG_C_CONFIG`) and begins the C++ language configuration path (`_LT_LANG_CXX_CONFIG`). The chunk stops inside the C++ HP-UX case arm at line 7198, so the remainder of C++ shared-library setup and later language tags continue outside this chunk.

## Public API Macros

- `LT_PREREQ(VERSION)` compares requested Libtool version against `LT_PACKAGE_VERSION` and fails with `m4_fatal` when too old.
- `LT_INIT([OPTIONS])` is the main entry point. It requires Autoconf 2.64, auxiliary directory setup, option/version helper macros from sibling m4 files, `ltmain.sh`, shell initialization, option parsing through `_LT_SET_OPTIONS`, default `LIBTOOL='$(SHELL) $(top_builddir)/libtool'`, and then `_LT_SETUP`.
- Compatibility aliases map `AC_PROG_LIBTOOL` and `AM_PROG_LIBTOOL` to `LT_INIT`.
- `LT_OUTPUT` emits and executes a `config.lt` helper for early libtool generation before `AC_OUTPUT`. It supports `--help`, `--version`, `--quiet`, and `--debug`, initializes quoting state, emits accumulated libtool commands, and runs the generated helper.
- `LT_SUPPORTED_TAG(TAG)` is an Autoconf trace hook used to discover supported `--tag` values.
- `LT_LANG(LANG)` enables language-specific libtool tags for `C`, `C++`, `Objective-C`, `Objective-C++`, `Microsoft Macro Assembler`, `Go`, `Java`, `Fortran 77`, `Fortran`, and `Windows Resource`.
- `LT_PATH_LD` locates the linker and determines whether it is GNU ld.
- `LT_PATH_NM` locates a BSD/MS-compatible `nm` or `dumpbin` and identifies its output interface.
- `LT_CMD_MAX_LEN` determines the maximum usable command-line length.
- `LT_SYS_DLOPEN_SELF` probes `dlopen` support and whether a program can dlopen itself, including a static self-dlopen test where applicable.
- `LT_LIB_M` finds the math library, with platform exemptions for systems where `libm` is absent or folded into libc.

Obsolete compatibility macros are also declared: `AC_LIBTOOL_CXX`, `AC_LIBTOOL_F77`, `AC_LIBTOOL_FC`, `AC_LIBTOOL_GCJ`, `AC_LIBTOOL_RC`, `AC_LIBTOOL_COMPILER_OPTION`, `AC_LIBTOOL_LINKER_OPTION`, `AC_LIBTOOL_SYS_MAX_CMD_LEN`, `AC_LIBTOOL_DLOPEN_SELF`, `AM_PROG_LD`, `AC_PROG_LD`, `AM_PROG_NM`, `AC_PROG_NM`, `AC_PATH_TOOL_PREFIX`, and `AC_CHECK_LIBM`.

## Macro Families and Internal APIs

### Initialization and Output Accumulation

`_LT_SETUP` is the central setup macro called by `LT_INIT`. It requires host/build canonicalization, compiler and linker discovery, file command probes, archive setup, shell feature checks, sysroot handling, object-directory detection, symbol parsing, and C-tag configuration. It initializes global state such as:

- `ofile=libtool`
- `can_build_shared=yes`
- `libext=a`
- `with_gnu_ld=$lt_cv_prog_gnu_ld`
- fallback `CC`, `LTCC`, `LTCFLAGS`, `LD`, and `ac_objext`
- `MAGIC_CMD=file` when dependency checking needs file magic

The generated libtool output is accumulated in M4 macros:

- `_LT_CONFIG_LIBTOOL_INIT` appends initialization snippets to `_LT_OUTPUT_LIBTOOL_INIT`.
- `_LT_CONFIG_LIBTOOL` appends generation commands to `_LT_OUTPUT_LIBTOOL_COMMANDS`.
- `_LT_CONFIG_SAVE_COMMANDS` appends both command and init fragments.
- `_LT_CONFIG_COMMANDS` installs the accumulated command stream into `AC_CONFIG_COMMANDS([libtool], ...)`, or delegates to `$CONFIG_LT` if `LT_OUTPUT` has already generated the helper.
- `_LT_CONFIG(TAG)` writes the primary `libtool` script for the C/default tag, then appends tag-specific configuration blocks for additional tags.

The generated script begins with `_LT_COPYING`, `_LT_LIBTOOL_TAGS`, `LT_SYS_LIBRARY_PATH` defaults, non-tagged and tagged configuration variable declarations, shared helper shell functions, AIX `COLLECT_NAMES` handling, and the contents of `ltmain.sh`.

### Declaration Dictionary

`_LT_DECL` and `_LT_TAGDECL` build an M4 dictionary of variables to export into `config.status` and the generated `libtool` script. The dictionary records:

- the public libtool variable name,
- the internal configure variable name,
- quoting mode (`0`, `1`, `2`, or literal value),
- description text,
- whether the variable is tag-specific.

Filtering helpers (`lt_decl_tag_varnames`, `lt_decl_quote_varnames`, `lt_decl_dquote_varnames`, `lt_decl_varnames_tagged`, `lt_decl_all_varnames`) drive quote escaping and generated variable output. `_LT_LIBTOOL_DECLARE`, `_LT_LIBTOOL_CONFIG_VARS`, and `_LT_LIBTOOL_TAG_VARS` turn dictionary entries into shell assignments in the libtool script.

### Shell, Quoting, and Shared Helpers

The chunk defines robust shell utilities used both during configure and inside generated libtool:

- `_LT_PREPARE_SED_QUOTE_VARS` defines sed substitutions for single-quote, double-quote, variable-delay, and glob-avoidance escaping.
- `_LT_PROG_ECHO_BACKSLASH` selects `print -r`, `printf`, or a here-doc fallback to produce a backslash-preserving `ECHO`; also defines `func_echo_all`.
- `_LT_GENERATED_FILE_INIT` creates executable child scripts with M4sh initialization.
- `_LT_PREPARE_CC_BASENAME` and `_LT_CC_BASENAME(CC)` define and run `func_cc_basename`, stripping wrappers such as `compile`, `ccache`, `distcc`, `purify`, options, paths, and host prefixes.
- `_LT_PREPARE_MUNGE_PATH_LIST` defines `func_munge_path_list`, which prepends, appends, or replaces space-separated directory lists according to colon-separated `LT_SYS_LIBRARY_PATH` syntax.
- `_LT_FILEUTILS_DEFAULTS` provides fallback `CP`, `MV`, and `RM` commands.

### Language Tag Management

The file starts with C support enabled by default and tracks additional tags in `_LT_TAGS`. `_LT_LANG(LANGNAME)` ensures each tag is configured at most once, announces it through `LT_SUPPORTED_TAG`, appends to `_LT_TAGS`, and calls `_LT_LANG_${LANGNAME}_CONFIG`.

Fallback `AC_PROG_ML64` and `AC_PROG_GO` implementations are provided if Autoconf does not define them. `_LT_LANG_DEFAULT_CONFIG` hooks existing or future language-probe macros so that calling `AC_PROG_CXX`, `AC_PROG_F77`, `AC_PROG_FC`, `AC_PROG_GCJ`, `AC_PROG_GO`, `AC_PROG_OBJC`, `AC_PROG_OBJCXX`, `AC_PROG_ML64`, or `LT_PROG_RC` also enables the corresponding libtool tag.

## Control Flow

The main configure-time flow is:

1. `LT_INIT` is expanded by a consuming `configure.ac`.
2. It requires helper m4 files, parses Libtool options, sets `LIBTOOL_DEPS` and `LIBTOOL`, and invokes `_LT_SETUP`.
3. `_LT_SETUP` declares common variables and requires discovery macros for shell, linker, archiver, file command, sysroot, object directory, static archive, global symbols, and dynamic linker support.
4. `_LT_SETUP` configures the default C tag by calling `_LT_LANG_C_CONFIG`, then arranges default future language hooks through `_LT_LANG_DEFAULT_CONFIG`, and finally registers output generation through `_LT_CONFIG_COMMANDS`.
5. `_LT_LANG_C_CONFIG` pushes the C language, initializes compile/link test source text, saves compiler/linker warning boilerplate, and runs the ordered probe sequence:
   - `_LT_COMPILER_NO_RTTI`
   - `_LT_COMPILER_PIC`
   - `_LT_COMPILER_C_O`
   - `_LT_COMPILER_FILE_LOCKS`
   - `_LT_LINKER_SHLIBS`
   - `_LT_SYS_DYNAMIC_LINKER`
   - `_LT_LINKER_HARDCODE_LIBPATH`
   - `LT_SYS_DLOPEN_SELF`
   - `_LT_CMD_STRIPLIB`
6. C configuration decides `enable_shared` and `enable_static`, applies AIX-specific static/shared namespace constraints, then emits the default configuration through `_LT_CONFIG`.
7. Additional languages follow the same tag model, but this chunk only begins C++ configuration. `_LT_LANG_CXX_CONFIG` switches `CC`, `CFLAGS`, `LD`, `GCC`, linker cache variables, and tag-specific compiler variables to their C++ equivalents before probing C++ shared-library behavior.

The order of probes is intentionally stateful. Several comments warn that macros lack encapsulation and should not be reordered because later checks depend on values set by earlier checks, such as `lt_prog_compiler_wl`, `pic_flag`, `archive_cmds`, `with_gnu_ld`, `deplibs_check_method`, and symbol parsing commands.

## Platform and Feature Probes

### Compiler and Linker Basics

`_LT_ENABLE_LOCK` parses `--disable-libtool-lock`, defaults `enable_libtool_lock=yes`, and adjusts `LD` or compiler flags for ABI-specific platforms:

- HP-UX IA64 detects 32/64-bit mode from `$FILECMD`.
- IRIX and MIPS64 Linux derive linker emulation from object file format.
- x86_64, PowerPC, s390, and SPARC Linux-like systems select GNU ld emulations for 32/64-bit compilation.
- SCO may add `-belf`.
- Solaris may add 64-bit GNU/native linker flags and `_sol2` GNU ld emulation.

`_LT_COMPILER_OPTION` and `_LT_LINKER_OPTION` are generic cached probes that inject flags into compile/link commands, compare warning output against saved boilerplate, and run success/failure actions.

`_LT_COMPILER_C_O` tests whether the active compiler supports `-c -o` with an output directory. `_LT_COMPILER_FILE_LOCKS` uses that result plus hard-link checks to decide whether libtool must lock object files for parallel builds.

`_LT_COMPILER_PIC` computes compiler wrapper flag (`wl`), PIC flag, static-link flag, then validates PIC and static flags. It has separate C++ and non-C++ branches and broad platform/compiler cases for GCC, G++, MS/Windows, Darwin, AIX, AmigaOS, HP-UX, QNX, Solaris, OSF, IBM XL, Intel, Portland Group/NVIDIA, NAG, Tiny C, SlimCC, and others.

### Archive and File Utilities

`_LT_PROG_AR` locates `ar`, reconciles historical `AR_FLAGS` with Automake `ARFLAGS`, and tests `@file` response-file support.

`_LT_CMD_OLD_ARCHIVE` locates `strip` and `ranlib`, sets default static archive commands, postinstall/postuninstall commands, and enables old-archive extraction locking on Darwin.

`_LT_PATH_DD` and `_LT_CMD_TRUNCATE` find a reliable binary truncation command, preferring `dd bs=4096 count=1` and falling back to `$SED -e 4q`.

`_LT_CMD_STRIPLIB` decides whether shared libraries can be stripped with GNU strip, elftoolchain strip on FreeBSD, or Darwin strip flags.

### Dynamic Linker Characteristics

`_LT_SYS_DYNAMIC_LINKER` initializes and declares dynamic-loader state:

- naming/versioning: `version_type`, `libname_spec`, `library_names_spec`, `soname_spec`, `shrext_cmds`
- install/uninstall hooks: `postinstall_cmds`, `postuninstall_cmds`, `finish_cmds`, `finish_eval`, `install_override_mode`
- runtime search state: `shlibpath_var`, `runpath_var`, `shlibpath_overrides_runpath`, `sys_lib_search_path_spec`, `sys_lib_dlsearch_path_spec`
- policy flags: `need_lib_prefix`, `need_version`, `hardcode_into_libs`

It derives GCC search paths from `-print-search-dirs` and `-print-multi-os-directory`, canonicalizes them with AWK, and handles Windows drive syntax. It then selects host-specific dynamic-loader semantics for AIX, AmigaOS, BeOS, BSDI, Cygwin/MinGW/MSVC/Windows, Darwin, DGUX, FreeBSD/DragonFly/MidnightBSD, Haiku, HP-UX, Interix, IRIX/NonStop, mlibc, Android, GNU/Linux and GNU variants, NetBSD, NewsOS, QNX, OpenBSD, OS/2, OSF, RDOS, SerenityOS, Solaris, SunOS, SysV, SCO/UnixWare/OpenUNIX, TPF, UTS, Emscripten, and fallback unsupported systems.

The macro also snapshots unaugmented `sys_lib_dlsearch_path_spec`, applies `LT_SYS_LIBRARY_PATH` using `func_munge_path_list`, and records `configure_time_lt_sys_library_path` for generated libtool defaults.

### Library Recognition and Tool Paths

`_LT_CHECK_MAGIC_METHOD` selects how libtool recognizes dependent shared libraries. Possible methods are `pass_all`, `file_magic REGEX`, `match_pattern REGEX`, `unknown`, or `none`. The platform cases cover AIX, BeOS, BSDI, Cygwin, MinGW/Windows, Darwin, FreeBSD, Haiku, HP-UX, Interix, IRIX, mlibc, Linux/GNU variants, NetBSD, NewsOS, QNX, OpenBSD, OSF, RDOS, SerenityOS, Solaris, SCO/SysV/UnixWare, TPF, and OS/2. It also sets Windows-specific nocase glob handling for native builds.

`_LT_PATH_TOOL_PREFIX` and `_LT_PATH_MAGIC` locate a `file` command, optionally prefixed by the host tool prefix, and warn if file-magic output does not match the expected dependency-recognition regex.

`_LT_CHECK_SHAREDLIB_FROM_LINKLIB` chooses how to derive a runtime DLL/shared-library name from an import library. Windows-like hosts use `dlltool` capability detection to choose `func_cygming_dll_for_implib` or a fallback function from `ltmain.sh`; other hosts use `$ECHO`.

`_LT_PATH_MANIFEST_TOOL` detects Microsoft `mt` by checking for "Manifest Tool" output and otherwise disables it with `MANIFEST_TOOL=:`. This state is used by Windows/MSVC postlink commands.

`_LT_DLL_DEF_P(FILE)` is a shell predicate for Windows `.def` files, synchronized with `ltmain.sh`'s `func_dll_def_p`.

### Symbol Extraction

`_LT_CMD_GLOBAL_SYMBOLS` constructs:

- `global_symbol_pipe`
- `global_symbol_to_cdecl`
- `global_symbol_to_import`
- `global_symbol_to_c_name_address`
- `global_symbol_to_c_name_address_lib_prefix`
- `nm_interface`
- `nm_file_list_spec`

It chooses symbol classes by platform and GNU/non-GNU nm behavior, supports MS `dumpbin`, handles CRLF in MinGW builds, tests both no-underscore and underscore prefixes, builds a small test object, pipes `nm` output through the generated parser, then compiles and links a generated C table of preloaded symbols to prove the pipeline works.

This macro depends on C toolchain state, `$NM`, `$AWK`, `$SED`, `$GREP`, `$global_symbol_pipe`, and `$lt_prog_compiler_no_builtin_flag`. It directly affects `-dlpreopen` and symbol export behavior in the generated libtool script.

### Shared Library Link Commands

`_LT_LINKER_SHLIBS(TAG)` is the largest complete macro in this chunk. It decides whether the active compiler/linker supports shared libraries and fills tag-specific commands:

- `archive_cmds`
- `archive_expsym_cmds`
- `module_cmds`
- `module_expsym_cmds`
- `old_archive_from_new_cmds`
- `old_archive_from_expsyms_cmds`
- `export_symbols_cmds`
- `extract_expsyms_cmds`
- `export_dynamic_flag_spec`
- `whole_archive_flag_spec`
- `allow_undefined_flag`
- `no_undefined_flag`
- hardcode behavior variables
- `link_all_deplibs`
- `file_list_spec`
- `prelink_cmds`
- `postlink_cmds`

For non-C++ tags, it initializes conservative defaults, decides whether to use GNU ld's interface, probes anonymous version-script support, and handles GNU ld and native linker branches separately. Covered linker families include GNU ld on ELF, AIX, AmigaOS, BeOS, Windows import libraries, Haiku, OS/2, Interix, mlibc, GNU/Linux, NetBSD, Solaris, SCO/UnixWare, SunOS, and native linkers for AIX, Windows/MSVC, Darwin, DGUX, FreeBSD, HP-UX, IRIX, OpenBSD, OSF, Solaris, SysV, SCO, and UTS.

For C++ tags, `_LT_LINKER_SHLIBS` has a separate symbol-export prelude and platform handling, but C++ also has additional bespoke logic in `_LT_LANG_CXX_CONFIG` later in this chunk. The range stops before that bespoke C++ macro finishes.

After selecting commands, `_LT_LINKER_SHLIBS` tests whether `-lc` must be explicitly added when building shared libraries, then declares all resulting tag variables for libtool output.

## State Variables and Side Effects

Important configure-time state mutated or declared in this chunk includes:

- tool paths: `SHELL`, `ECHO`, `SED`, `GREP`, `EGREP`, `FGREP`, `OBJDUMP`, `FILECMD`, `MAGIC_CMD`, `AR`, `STRIP`, `RANLIB`, `LD`, `NM`, `DUMPBIN`, `DLLTOOL`, `MANIFEST_TOOL`, `lt_DD`
- compiler state: `CC`, `CXX`, `CFLAGS`, `CXXFLAGS`, `GCC`, `GXX`, `LTCC`, `LTCFLAGS`, `compiler`, `compiler_DEFAULT`, `cc_basename`, `ac_ext`, `objext`
- linker state: `with_gnu_ld`, `lt_cv_prog_gnu_ld`, `lt_cv_path_LD`, `reload_flag`, `reload_cmds`, `wlarc`, `runpath_var`
- library policy: `enable_shared`, `enable_static`, `enable_fast_install`, `enable_dlopen`, `enable_dlopen_self`, `enable_dlopen_self_static`, `enable_shared_with_static_runtimes`, `can_build_shared`, `need_locks`
- generated libtool settings: `objdir`, `libext`, `shrext_cmds`, `version_type`, `library_names_spec`, `soname_spec`, `postinstall_cmds`, `finish_cmds`, `hardcode_*`, `sys_lib_*search_path_spec`, `variables_saved_for_relink`
- symbol/export state: `global_symbol_pipe`, `global_symbol_to_cdecl`, `export_symbols_cmds`, `exclude_expsyms`, `include_expsyms`, `always_export_symbols`
- platform specifics: `HPUX_IA64_MODE`, `aix_use_runtimelinking`, `aix_libpath`, `with_aix_soname`, `shared_archive_member_spec`, `lt_cv_irix_exported_symbol`, `supports_anon_versioning`

Most results are stored in Autoconf cache variables (`lt_cv_*`, `ac_cv_*`) and then copied into normal shell variables and `_LT_DECL`/`_LT_TAGDECL` declarations. Several probes create and delete `conftest*`, `.libs`, temporary `.def`, `.ver`, `.expsym`, `.manifest`, `.dSYM`, and archive files.

## Dependencies

This chunk depends heavily on Autoconf/M4 primitives and sibling Libtool macro files:

- Autoconf macros: `AC_DEFUN`, `AC_REQUIRE`, `AC_BEFORE`, `AC_PREREQ`, `AC_ARG_WITH`, `AC_ARG_ENABLE`, `AC_ARG_VAR`, `AC_CHECK_TOOL(S)`, `AC_CHECK_PROG(S)`, `AC_PATH_PROGS_FEATURE_CHECK`, `AC_CACHE_CHECK`, `AC_CACHE_VAL`, `AC_COMPILE_IFELSE`, `AC_LINK_IFELSE`, `AC_TRY_EVAL`, `AC_LANG_PUSH`, `AC_LANG_POP`, `AC_LANG_PROGRAM`, `AC_LANG_SOURCE`, `AC_CONFIG_COMMANDS`, `AC_SUBST`, `AC_DEFINE_UNQUOTED`, `AC_MSG_*`.
- M4 helpers from `ltsugar.m4`/related files: `lt_if_append_uniq`, `lt_dict_add_subkey`, `lt_dict_fetch`, `lt_dict_filter`, `lt_join`, `lt_combine`, `m4_append`, `m4_require`, and the `LTOPTIONS_VERSION`, `LTSUGAR_VERSION`, `LTVERSION_VERSION`, `LTOBSOLETE_VERSION` marker macros.
- Option macros not defined in this chunk, especially `_LT_SET_OPTIONS`, `enable_shared`, `enable_static`, `enable_fast_install`, `enable_dlopen`, and AIX soname options.
- `ltmain.sh` runtime functions referenced but not defined here, including Windows DLL helpers (`func_win32_libid`, `func_cygming_dll_for_implib`, `func_cygming_dll_for_implib_fallback`), path conversion functions, install helpers, and general libtool command execution.
- External tools: compiler drivers, linker, `ar`, `ranlib`, `strip`, `nm`, `dumpbin`, `dlltool`, `objdump`, `file`, `sed`, `grep`, `awk`, `sort`, `uniq`, `diff`, `cmp`, `dd`, `ldconfig`, `dump`, `strings`, `lipo`, `otool`, `nmedit`, `dsymutil`, `cmd`, `cygpath`, `mt`, and platform tools such as `emxexp`, `emximp`, and `a2ixlibrary`.

## Risks and Fragile Areas

- Probe ordering is fragile. `_LT_LANG_C_CONFIG` explicitly warns that related macros are not encapsulated; reordering can corrupt shared state used by later checks.
- The file embeds shell code inside M4 strings, often with multiple levels of quoting. Changes to quoting, variable names, or command separators can break generated `configure`, `config.status`, `config.lt`, or `libtool` scripts.
- Many platform branches use historical toolchain heuristics keyed by `host_os`, `host_cpu`, compiler basename, and command-output regexes. These can go stale or mis-detect newer compilers that mimic older names.
- Windows/MSVC logic changes `libext` to `lib` and `shrext_cmds` to `.dll` inside shared-library probes. That has global impact on generated libtool behavior.
- `_LT_SYS_DYNAMIC_LINKER` and `_LT_LINKER_SHLIBS` both affect hardcoding and runtime search variables; inconsistent edits can produce libraries that link but fail at runtime.
- `LT_SYS_LIBRARY_PATH` is intentionally applied to configure-time runtime search paths but also persisted separately for generated libtool defaults. Incorrect munging can silently alter relink and wrapper behavior.
- Several probes run generated binaries (`LT_SYS_DLOPEN_SELF`, some linker tests) unless cross-compiling. Cross builds receive conservative or `unknown` values and may rely on platform defaults.
- `_LT_CMD_GLOBAL_SYMBOLS` tests a generated preloaded-symbol table. Small regex changes can disable `global_symbol_pipe` and break `-dlpreopen` or export-symbol generation.
- AIX handling is especially risky because `with_aix_soname`, runtime linking, import files, archive members, default libpath discovery, and static/shared namespace choices are interdependent.
- The C++ macro beginning near line 6596 temporarily overwrites `CC`, `CFLAGS`, `LD`, `GCC`, and linker cache variables with C++ equivalents. Failure to restore these later would contaminate subsequent language tags; the restore code is outside this chunk.

## Unresolved Cross-Chunk References

- `_LT_SET_OPTIONS`, option defaults, and AIX soname option parsing are required by `LT_INIT` and many AIX branches but are defined in companion macro files outside this chunk.
- `_LT_DECL_EGREP`, `_LT_DECL_OBJDUMP`, `_LT_DECL_DLLTOOL`, `_LT_DECL_FILECMD`, `_LT_DECL_SED`, `_LT_CHECK_SHELL_FEATURES`, and `_LT_PATH_CONVERSION_FUNCTIONS` are required here but their definitions appear after this chunk or in other files.
- Runtime shell functions referenced in generated libtool commands come from `ltmain.sh`, not this m4 chunk.
- `_LT_LANG_CXX_CONFIG` is incomplete at line 7198. The next chunk must cover the remaining HP-UX C++ branch, restoration of saved C toolchain state, dependency extraction for C++ runtime libraries, `_LT_CONFIG(CXX)`, and any subsequent language configuration macros.
- Later language tags (`F77`, `FC`, `GCJ`, `ML64`, `GO`, `OBJC`, `OBJCXX`, `RC`) are referenced by `LT_LANG` and `_LT_LANG_DEFAULT_CONFIG`, but their configuration macro bodies are outside this requested range.
- `_LT_SYS_HIDDEN_LIBDEPS` is referenced by language-specific hidden dependency handling later in the file and is not part of this chunk.
