## `sources/binutils-gdb/libtool.m4` (chunk 1 of 2)

Purpose: this is a vendored GNU Libtool `m4` macro library used by Autoconf to detect host/compiler/linker behavior and generate the project’s `libtool` helper script plus related `config.status` fragments. In this visible chunk, the file establishes the core initialization path, variable-declaration machinery, tool discovery, shared-library/linker probing, and language-specific configuration for C/C++/Fortran/GCJ/RC.

Important symbols and configuration:
- Entry points: `LT_PREREQ`, `LT_INIT`, `LT_OUTPUT`, `LT_LANG`, `LT_SUPPORTED_TAG`.
- Setup pipeline: `LT_INIT` requires Autoconf support macros, loads libtool support files, sets `LIBTOOL`, then runs `_LT_SETUP`, which in turn canonicalizes build/host, finds `CC/LD/NM`, prepares quoting helpers, and selects the default C configuration.
- Generated-script machinery: `_LT_CONFIG_LIBTOOL_INIT`, `_LT_CONFIG_LIBTOOL`, `_LT_CONFIG_COMMANDS`, `_LT_CONFIG`, `_LT_GENERATED_FILE_INIT` accumulate shell fragments and emit `libtool` or `config.lt`.
- Declaration system: `_LT_DECL`, `_LT_TAGDECL`, `_LT_LIBTOOL_DECLARE`, `_LT_CONFIG_STATUS_DECLARATIONS` build a dictionary of config variables and control how they are quoted and written into generated shell.
- Tool/path probes: `LT_PATH_LD`, `LT_PATH_NM`, `_LT_PATH_MAGIC`, `_LT_DECL_SED`, `_LT_DECL_EGREP`, `_LT_DECL_OBJDUMP`, `LT_CMD_MAX_LEN`.
- ABI/linking probes: `_LT_CHECK_MAGIC_METHOD`, `_LT_SYS_DYNAMIC_LINKER`, `_LT_LINKER_SHLIBS`, `_LT_LINKER_HARDCODE_LIBPATH`, `_LT_CMD_OLD_ARCHIVE`, `_LT_CMD_GLOBAL_SYMBOLS`, `_LT_COMPILER_PIC`, `LT_SYS_DLOPEN_SELF`.
- Language configs: `_LT_LANG_C_CONFIG`, `_LT_LANG_CXX_CONFIG`, `_LT_LANG_F77_CONFIG`, `_LT_LANG_FC_CONFIG`, `_LT_LANG_GCJ_CONFIG`, `_LT_LANG_RC_CONFIG`.
- Platform-specialized helpers are heavily visible for Darwin/macOS (`_LT_REQUIRED_DARWIN_CHECKS`, `_LT_DARWIN_LINKER_FEATURES`) and AIX (`_LT_SYS_MODULE_PATH_AIX`), plus large host OS dispatch tables in `_LT_SYS_DYNAMIC_LINKER` and `_LT_LINKER_SHLIBS`.

Dependencies:
- Autoconf/M4 primitives: `AC_DEFUN`, `m4_defun`, `AC_REQUIRE`, `AC_CACHE_CHECK`, `AC_LINK_IFELSE`, `AC_LANG_*`, `AC_CHECK_TOOL`, `AC_CHECK_LIB`, `AC_CHECK_FUNC`, `AC_SUBST`, `AC_DEFINE_UNQUOTED`.
- External tools detected or assumed: `cc/gcc`, `ld`, `nm`, `objdump`, `sed`, `grep/egrep/fgrep`, `awk`, `ar`, `ranlib`, `strip`, `file`, `dump`, `sysctl`, Darwin tools like `dsymutil`, `nmedit`, `lipo`, `otool`.
- Generated output depends on `ltmain.sh`, referenced by `_LT_PROG_LTMAIN`.

Integration role:
- This file sits in the configure-time toolchain layer, not the runtime/compiler implementation layer.
- It translates host/compiler/linker facts into shell variables used by the generated `libtool` script, which then standardizes how libraries/modules are built across subprojects in the `binutils-gdb` tree.
- The language-tag system allows one generated `libtool` to carry separate linker/compiler rules for C, C++, Fortran, Java, and Windows resource compilation.

Risks and fragility:
- The macro set is large, stateful, and order-sensitive; comments explicitly warn against reordering several probe sequences.
- Quoting is intricate (`sed_quote_subst`, `double_quote_subst`, delayed variable/single-quote substitutions). Small edits can break generated shell in non-obvious ways.
- Many checks compile/link/run probe binaries; cross-compilation paths degrade to guesses or `unknown`.
- Platform tables are highly manual and long-lived; stale host/linker knowledge can mis-detect modern toolchains or unusual cross environments.
- Shared-library behavior is inferred from linker version strings and shell parsing of verbose compiler output, both brittle interfaces.
- This visible chunk ends mid-definition of `_LT_PROG_XSI_SHELLFNS`, so shell helper generation is incomplete in the provided excerpt.

Study notes:
- Best reading path: `LT_INIT` -> `_LT_SETUP` -> `_LT_LANG_C_CONFIG` -> `_LT_COMPILER_PIC` / `_LT_LINKER_SHLIBS` / `_LT_SYS_DYNAMIC_LINKER` -> `_LT_CONFIG`.
- Treat `_LT_DECL` and friends as the internal schema for everything later written into `libtool`.
- `_LT_LINKER_SHLIBS` answers “how do we build shared libs on this platform/toolchain”; `_LT_SYS_DYNAMIC_LINKER` answers “how are they named/loaded/searched at runtime”.
- The file is effectively a configure-time portability database encoded as M4 + shell fragments, not just a small macro wrapper.
