# Chunk Research: chunk_252523a3eca2_0002

Source path: `sources/libtool/m4/libtool.m4`
Line range: 7199-8930

## Scope

This chunk starts in the middle of `_LT_LANG_CXX_CONFIG`, inside the host/OS dispatch that selects C++ shared-library link behavior. It then closes `_LT_LANG_CXX_CONFIG`, defines the hidden-library-dependency probe used by several language tags, defines language tag configuration macros for Fortran 77, Fortran, GCJ, ML64, Go, Objective-C, Objective-C++, and Windows resources, and ends with tool declaration and path-conversion helper macros.

The visible code is Autoconf M4 plus shell fragments that are expanded into `configure`. It primarily populates libtool tag variables through `_LT_TAGVAR`, emits tool checks through `AC_CHECK_TOOL`/`AC_CHECK_PROG`, and declares variables for later `_LT_CONFIG` serialization into the generated `libtool` script.

## APIs And Macros Defined

- Tail of `_LT_LANG_CXX_CONFIG` configures C++ shared-library support for host patterns including Interix, IRIX, Linux/GNU variants, NetBSD, OpenBSD, OSF/Tru64, Solaris, UnixWare/SCO, QNX, Emscripten, and unsupported fallbacks. It sets tag-specific `archive_cmds`, `archive_expsym_cmds`, `old_archive_cmds`, `hardcode_*`, `export_dynamic_flag_spec`, `whole_archive_flag_spec`, `link_all_deplibs`, `output_verbose_link_cmd`, and `ld_shlibs`.
- `_LT_FUNC_STRIPNAME_CNF` defines shell function `func_stripname_cnf`, a configure-safe prefix/suffix stripper using `$ECHO` and `$SED`.
- `_LT_SYS_HIDDEN_LIBDEPS([TAGNAME])` compiles a tag-specific test source, runs `$output_verbose_link_cmd`, parses compiler/linker verbose output, and declares `compiler_lib_search_dirs`, `predep_objects`, `postdep_objects`, `predeps`, `postdeps`, and `compiler_lib_search_path`.
- `_LT_LANG_F77_CONFIG([TAG])` and `_LT_LANG_FC_CONFIG([TAG])` configure Fortran 77 and modern Fortran libtool tags. Both initialize shared/static defaults, set test source/link snippets, remap `CC`/`CFLAGS` to the Fortran compiler variables, run common compiler/linker probes, and call `_LT_CONFIG`.
- `_LT_LANG_GCJ_CONFIG([TAG])`, `_LT_LANG_ML64_CONFIG([TAG])`, `_LT_LANG_GO_CONFIG([TAG])`, `_LT_LANG_OBJC_CONFIG([TAG])`, `_LT_LANG_OBJCXX_CONFIG([TAG])`, and `_LT_LANG_RC_CONFIG([TAG])` configure Java, ML64 assembler, Go, Objective-C, Objective-C++, and resource-compiler tags.
- `LT_PROG_ML64`, `LT_PROG_OBJC`, `LT_PROG_OBJCXX`, `LT_PROG_GCJ`, `LT_PROG_GO`, and `LT_PROG_RC` locate language/tool compilers and substitute relevant flag variables.
- `_LT_DECL_EGREP`, `_LT_DECL_OBJDUMP`, `_LT_DECL_DLLTOOL`, `_LT_DECL_FILECMD`, and `_LT_DECL_SED` declare external tool variables used by generated libtool logic.
- `_LT_CHECK_SHELL_FEATURES` detects `unset` support and ASCII/EBCDIC newline/space conversion commands.
- `_LT_PATH_CONVERSION_FUNCTIONS` chooses build-to-host and build-to-tool filename conversion functions for MinGW, Windows, Cygwin, and default Unix-like cases, and probes `cygpath`/`cmd` behavior for Windows-family native builds.

## Control Flow

The first visible control flow continues a large `case $host_os in` from the previous chunk. Each host arm may further dispatch on `$cc_basename`, `$GXX`, `$with_gnu_ld`, `$host`, `$host_cpu`, compiler version output, ELF detection, or presence of platform files such as `/usr/libexec/ld.so`. The result is a set of shell variable assignments that later libtool link actions execute.

After the C++ host dispatch, `_LT_LANG_CXX_CONFIG` reports whether shared libraries are supported, disables `can_build_shared` if needed, stores C++ tag `GCC` and `LD`, then invokes a fixed-order sequence of common probes: `_LT_SYS_HIDDEN_LIBDEPS`, `_LT_COMPILER_PIC`, `_LT_COMPILER_C_O`, `_LT_COMPILER_FILE_LOCKS`, `_LT_LINKER_SHLIBS`, `_LT_SYS_DYNAMIC_LINKER`, `_LT_LINKER_HARDCODE_LIBPATH`, and `_LT_CONFIG`. It then restores saved C/C++ compiler and linker state.

`_LT_SYS_HIDDEN_LIBDEPS` has the densest internal runtime flow. It emits a small source file selected by tag, disables LTO-related flags for the probe, compiles through `AC_TRY_EVAL(ac_compile)`, evaluates `$output_verbose_link_cmd`, and parses tokens. Before seeing `conftest.$objext`, `-L`/`-R` paths are collected into `compiler_lib_search_path` and object tokens into `predep_objects`; after the test object, `-L`/`-R`/`-l`/Clang runtime archives become `postdeps` and objects become `postdep_objects`. It then applies C++/Interix overrides and derives `compiler_lib_search_dirs`.

The language tag config macros all follow a similar pattern: push/save language state, set source and object extensions, define small compile/link tests, call boilerplate collectors, save global `CC`/`CFLAGS`/`GCC`, substitute the tag compiler, run common feature probes if a compiler is present, call `_LT_CONFIG`, and restore global state.

`_LT_PATH_CONVERSION_FUNCTIONS` uses cached Autoconf checks and nested host/build `case`/`AS_CASE` dispatch. It decides conversion helper names first, then only runs the `cygpath` and `cmd /c` checks for Windows-family host/build combinations.

## State And Data Effects

- Most assignments are to libtool tag variables generated by `_LT_TAGVAR(..., $1)`. These become per-language configuration fields in the generated `libtool` script.
- The C++ branch can set global-ish configure variables such as `with_gnu_ld`, `runpath_var`, `output_verbose_link_cmd`, `can_build_shared`, `LDCXX`, `lt_cv_path_LDCXX`, and `lt_cv_prog_gnu_ldcxx`.
- `_LT_SYS_HIDDEN_LIBDEPS` writes temporary `conftest.$ac_ext`, may compile `conftest.$objext`, deletes `a.out`, `a.exe`, and attempts to delete `confest.$objext`, then restores `CFLAGS`.
- Fortran AIX handling may alter `enable_static`, append `RANLIB` to `archive_cmds`, and set `postinstall_cmds`.
- Objective-C and Objective-C++ config may append `gnustep-config --objc-flags` output to `OBJCFLAGS` or `OBJCXXFLAGS` when GNUstep is detected.
- Tool declaration macros set and `AC_SUBST` variables such as `GREP`, `EGREP`, `FGREP`, `OBJDUMP`, `DLLTOOL`, `FILECMD`, `SED`, `Xsed`, `OBJCFLAGS`, `OBJCXXFLAGS`, and `GCJFLAGS`.
- Shell/path macros cache `lt_cv_to_host_file_cmd`, `lt_cv_to_tool_file_cmd`, `lt_cv_cygpath_installed`, and `lt_cv_cmd_slashes`, then declare corresponding libtool variables.

## Dependencies

This chunk depends on Autoconf and Libtool macro infrastructure outside the range: `m4_defun`, `AC_DEFUN`, `AC_REQUIRE`, `m4_require`, `m4_if`, `AC_LANG_PUSH`, `AC_LANG_POP`, `AC_LANG_SAVE`, `AC_LANG_RESTORE`, `AC_CACHE_VAL`, `AS_CASE`, `AS_IF`, `AC_MSG_CHECKING`, `AC_MSG_RESULT`, `AC_MSG_ERROR`, `AC_CHECK_TOOL`, `AC_CHECK_PROG`, `AC_SUBST`, `_LT_TAGVAR`, `_LT_TAGDECL`, `_LT_DECL`, `_LT_CONFIG`, `_LT_TAG_COMPILER`, `_LT_CC_BASENAME`, and the common `_LT_COMPILER_*`/`_LT_LINKER_*` probes.

The shell fragments rely on configure variables and tools established elsewhere: `CC`, `CFLAGS`, `LD`, `GCC`, `GXX`, `G77`, `F77`, `FFLAGS`, `FC`, `FCFLAGS`, `GCJ`, `GCJFLAGS`, `ML64`, `ML64FLAGS`, `GOC`, `GOFLAGS`, `OBJC`, `OBJCFLAGS`, `OBJCXX`, `OBJCXXFLAGS`, `RC`, `host`, `host_os`, `host_cpu`, `build`, `with_gnu_ld`, `enable_shared`, `enable_static`, `can_build_shared`, `old_archive_cmds`, `reload_cmds`, `reload_flag`, `RANLIB`, `AR`, `AR_FLAGS`, `SED`, `GREP`, `ECHO`, `RM`, `NL2SP`, `lt_sysroot`, and `lt_cv_*` cache variables.

The generated link commands depend on platform linkers and compiler drivers accepting options such as `-shared`, `-G`, `-soname`, `-h`, `-rpath`, `--whole-archive`, `-z allextract`, `-retain-symbols-file`, Solaris mapfiles, OSF `-expect_unresolved`, Emscripten `-sSIDE_MODULE=2`, and compiler-specific template/prelink/archive modes.

## Risks And Invariants

- The line range begins inside an existing macro and host case. The first visible `fi`/`;;`/`esac` belongs to logic opened before line 7199, so this chunk is not syntactically standalone.
- The common probe order is explicitly marked fragile. Moving `_LT_SYS_HIDDEN_LIBDEPS`, `_LT_COMPILER_PIC`, `_LT_LINKER_SHLIBS`, `_LT_SYS_DYNAMIC_LINKER`, or `_LT_LINKER_HARDCODE_LIBPATH` can change downstream configure results.
- Host/compiler branches encode old platform quirks. Small quoting or option changes can break obscure compilers such as KAI C++, Intel C++ 7.x, PGI prelinking, Compaq C++, Sun C++, OSF C++, Solaris g++ 2.7, UnixWare CC, and Emscripten side modules.
- `_LT_SYS_HIDDEN_LIBDEPS` assumes `conftest.$objext` appears at most once in verbose output and tokenizes by shell words. Compiler output with spaces in paths or changed verbose formats can misclassify pre/post dependencies.
- The cleanup line removes `confest.$objext`, missing the `t` in `conftest`; if not compensated elsewhere, the compiled probe object may survive until broader configure cleanup.
- LTO flags are temporarily disabled only for recognized flag spellings. New compiler options that alter verbose-link output may still pollute dependency detection.
- Many generated command strings are single-quoted M4/shell fragments with embedded backticks, `$wl` quoting, and `~` command separators. Incorrect escaping can surface much later in generated `libtool`.
- For language tag macros, global `CC`, `CFLAGS`, and `GCC` are deliberately repurposed and then restored. Early errors or added exits in the middle of these macros risk leaking the tag compiler into subsequent checks.
- `enable_shared`/`enable_static` are shared policy variables even when probing a specific language tag. Failed or unsupported tag probes can affect global build decisions if the guard logic is changed.
- Windows path conversion depends on cached host/build classification and external `cygpath`/`cmd`; incorrect detection can make generated libtool pass unusable paths to compilers.

## Unresolved Cross-Chunk References

- The beginning of `_LT_LANG_CXX_CONFIG`, including its initial variable setup and earlier host branches, is before this chunk.
- Definitions and behavior of the common Libtool probe macros called here are outside this range.
- The implementation of conversion helpers such as `func_convert_file_msys_to_w32`, `func_convert_file_cygwin_to_w32`, `func_convert_file_nix_to_w32`, `func_convert_file_noop`, and related path helpers is outside this chunk.
- The declarations for `_LT_OBJECTIVE_C`, `_LT_OBJECTIVE_CXX`, `_LT_PROG_ECHO_BACKSLASH`, `_LT_FILEUTILS_DEFAULTS`, and `_LT_DECL` are outside this range.
- Consumers of the generated tag variables live in the generated `libtool` script and `ltmain.sh`, outside this source slice.
- The next chunk likely continues after `_LT_PATH_CONVERSION_FUNCTIONS` with additional shell/path helper definitions needed by the conversion function names selected here.
