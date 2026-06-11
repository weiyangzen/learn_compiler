# Research: sources/binutils-gdb/gprof/configure

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/gprof/configure`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/gprof/configure/chunk-64f396909f55-00001-of-00002_research.md` |
| 2 | 262144-495591 | `Docs/researches/chunks/sources/binutils-gdb/gprof/configure/chunk-64f396909f55-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-64f396909f55-00001-of-00002`

## `sources/binutils-gdb/gprof/configure` (chunk 1/2)

**Purpose**
This is the generated Autoconf 2.69 `configure` script for `gprof 2.46.50`. In this chunk it bootstraps a portable shell environment, parses user options, canonicalizes `build/host/target`, probes the C toolchain and core utilities, initializes Automake/Libtool state, and starts platform-specific shared-library/linker detection.

**Important symbols and configuration**
- Package identity: `PACKAGE_NAME`, `PACKAGE_TARNAME`, `PACKAGE_VERSION`, `PACKAGE_STRING`, `PACKAGE_URL`, `PACKAGE_BUGREPORT`.
- Core configure metadata:
  - `ac_unique_file="gprof.c"` anchors source-dir discovery.
  - `ac_subst_vars` lists Makefile substitutions such as `CC`, `CFLAGS`, `CPP`, `LD`, `AR`, `RANLIB`, `STRIP`, `NM`, `OBJDUMP`, `LLVM_CONFIG`, `LIBTOOL`, `USE_NLS`, install dirs, and Automake booleans.
  - `ac_user_opts` exposes supported flags: `--enable-shared`, `--enable-static`, `--enable-plugins`, `--enable-largefile`, `--enable-nls`, `--enable-werror`, `--enable-build-warnings`, `--with-gnu-ld`, `--with-libiconv-*`, `--with-libintl-*`, etc.
  - `ac_precious_vars` preserves user-supplied toolchain env like `CC`, `CFLAGS`, `LDFLAGS`, `LIBS`, `CPPFLAGS`, `CPP`.
- Shell/runtime helpers:
  - Generic helpers: `as_fn_unset`, `as_fn_set_status`, `as_fn_exit`, `as_fn_mkdir_p`, `as_fn_executable_p`, `as_fn_append`, `as_fn_arith`, `as_fn_error`.
  - C test helpers: `ac_fn_c_try_compile`, `ac_fn_c_try_cpp`, `ac_fn_c_try_run`, `ac_fn_c_try_link`, `ac_fn_c_check_header_*`, `ac_fn_c_check_func`.
- Generated configuration artifacts visible here:
  - `config.log`
  - `confdefs.h`
  - `ac_config_headers="$ac_config_headers gconfig.h:gconfig.in"`
  - `LIBTOOL='$(SHELL) $(top_builddir)/libtool'`

**Dependencies**
- Shell/tool basics: portable `/bin/sh`, `expr`, `sed`, `grep`, `egrep`, `fgrep`, `awk`, `mkdir`, `rm`, `ln`, `cp`, `mv`, `file`, `hostname`, `uname`.
- Autoconf aux files: `config.guess`, `config.sub`, `install-sh`/`install.sh`/`shtool`, `missing`, `depcomp`, `ltmain.sh`.
- Toolchain/binary tooling probes:
  - compiler/preprocessor: `CC`, `CPP`
  - linker/archive tools: `LD`, `AR`, `RANLIB`, `STRIP`, `NM`, `OBJDUMP`, `DUMPBIN`
  - Apple tools: `DSYMUTIL`, `NMEDIT`, `LIPO`, `OTOOL`, `OTOOL64`
  - LLVM/Clang plugin support: `LLVM_CONFIG`, `LLVMgold.so`, `liblto_plugin.so` variants.

**Integration role**
- This script is the build entrypoint for the `gprof` subtree.
- It converts user flags and environment into canonicalized tool/config variables that downstream `Makefile`/libtool logic will consume.
- It decides whether the build is native vs cross, whether dependency tracking is enabled, what compiler/linker modes are safe, and what shared/static library mechanisms are available on the host.
- It also prepares plugin-aware archive tooling by testing `ar`/`ranlib` `--plugin` support when Clang/GCC LTO plugins are discoverable.

**Key behaviors in this chunk**
- Very defensive shell normalization: re-exec with a better shell if needed, sanitize env vars, set locale/C locale, probe echo/printf behavior.
- Strict option parsing and validation, including absolute-path checks for install directories and cache poisoning checks for “precious” vars.
- Canonical triplet discovery via `config.guess`/`config.sub`.
- Standard compiler bring-up:
  - locate `CC`
  - verify compiler works
  - determine `EXEEXT`/`OBJEXT`
  - decide `cross_compiling`
  - probe GNU C, `-g`, C89 mode, `-c -o`.
- Standard header feature tests for ANSI/POSIX-style headers and feature macros, including `_GNU_SOURCE`, `_ALL_SOURCE`, `_POSIX_PTHREAD_SEMANTICS`, `_TANDEM_SOURCE`, and optional `__EXTENSIONS__`.
- Libtool-heavy platform probes:
  - linker flavor (`GNU ld` vs native)
  - `nm` interface parsing
  - max command length
  - PIC/static flags
  - dependent-library recognition strategy
  - platform-specific shared-library recipe selection.
- The chunk ends in the middle of GNU-ld shared-library handling, so later archive/link command setup is incomplete here.

**Risks**
- This is generated code: editing it directly is high-risk unless regeneration flow is understood.
- Heavy shell quoting and fallback logic make behavior brittle under nonstandard shells or aliased utilities.
- Cache/env consistency is enforced aggressively; stale `config.cache` or changed env can hard-fail configuration.
- Many platform branches are historic and difficult to reason about without testing on target systems.
- Several probes mutate tool variables (`CC`, `LD`, `AR`, `RANLIB`) based on host detection and plugin support, which can complicate reproducibility.
- Duplicate-looking checks are normal for Autoconf/Automake/Libtool composition, but they make auditing harder.

**Study notes**
- Best landmarks for future reading:
  - option parsing and `ac_user_opts`
  - `ac_fn_c_try_*` helper family
  - `ac_config_headers` and `ac_subst_vars`
  - Libtool sections keyed by `lt_cv_*`
  - plugin detection around `LLVM_CONFIG`, `plugin_file`, `plugin_option`
  - platform switches on `host_os`, `host_cpu`, `GCC`, `with_gnu_ld`
- If tracing a build issue, `config.log`, `confdefs.h`, and the cached `lt_cv_*` / `ac_cv_*` variables are the main evidence sources surfaced by this chunk.

### Chunk 2: `chunk-64f396909f55-00002-of-00002`

## `sources/binutils-gdb/gprof/configure`

**Purpose**  
This chunk is the late-stage, generated Autoconf/Libtool configuration logic for `gprof`. It determines host-specific shared-library/linker behavior, plugin and `dlopen` support, large-file/NLS/iconv/libintl setup, warning policy, native test capability, and finally emits `config.status`, `libtool`, `Makefile`, `testsuite/Makefile`, and `po/Makefile.in`.

**Important symbols and configuration**
- Libtool/shared-library policy:
  - `archive_cmds`, `archive_expsym_cmds`, `module_cmds`, `module_expsym_cmds`
  - `hardcode_libdir_flag_spec`, `hardcode_direct`, `hardcode_minus_L`, `hardcode_action`
  - `library_names_spec`, `soname_spec`, `shrext_cmds`, `version_type`
  - `enable_shared`, `enable_static`, `enable_fast_install`, `can_build_shared`
- Dynamic loading/plugin support:
  - `enable_dlopen`, `enable_dlopen_self`, `enable_dlopen_self_static`
  - `lt_cv_dlopen`, `lt_cv_dlopen_libs`
  - `plugins`, `maybe_plugins`, `ac_cv_search_dlsym`
- Large-file handling:
  - `enable_largefile`, `LARGEFILE_CPPFLAGS`
  - `_FILE_OFFSET_BITS`, `_LARGE_FILES`
  - Solaris-specific procfs compatibility gate for native `gdb` trees
- Internationalization:
  - `USE_NLS`, `LIBINTL`, `LTLIBINTL`, `LIBICONV`, `LTLIBICONV`
  - `MSGFMT`, `GMSGFMT`, `XGETTEXT`, `MSGMERGE`
  - `ALL_LINGUAS`, `CATALOGS`, `LINGUAS`, `POSUB`
- Warnings/test toggles:
  - `GCC_WARN_CFLAGS`, `GCC_WARN_CFLAGS_FOR_BUILD`, `WARN_CFLAGS`
  - `ERROR_ON_WARNING`, `NO_WERROR`
  - `NATIVE_TRUE` / `NATIVE_FALSE` from `gprof_cv_sys_native`

**Dependencies visible in this chunk**
- External tools and shell utilities:
  - compiler/linker toolchain: `CC`, `LD`, `NM`, `AR`, `RANLIB`, `STRIP`, `OBJDUMP`
  - text/build helpers: `awk`, `sed`, `grep`, `egrep`, `tr`, `strings`, `dump`, `ldconfig`
  - gettext tools: `msgfmt`, `gmsgfmt`, `xgettext`, `msgmerge`
- Referenced source/build assets:
  - `../bfd/development.sh`
  - `testsuite/tst-gmon.c`
  - `../gettext/uninstalled-config.sh`
  - `config.rpath`, `ltmain.sh`, `po/Make-in`, `po/POTFILES.in`, `po/LINGUAS`, `po/Makevars`
- Platform APIs/libraries:
  - `dlopen`/`dlsym`, `shl_load`, `dld_link`
  - `libdl`, `libdld`, `libsvld`, `libm`
  - Darwin CoreFoundation/CoreServices for locale preferences

**Integration role**
- This file is the build-time contract generator for `gprof`.
- It translates host/compiler/runtime probing into:
  - C preprocessor defines in generated config headers
  - link flags for shared/static builds and plugins
  - Makefile conditionals such as `MAINTAINER_MODE_*` and `NATIVE_*`
  - generated `libtool` and `config.status`, which downstream build steps consume
- The `gprof` testsuite integration is explicit: `gprof_cv_sys_native` compiles/runs `testsuite/tst-gmon.c` to decide whether runtime profiling tests are enabled.

**Risks and noteworthy behavior**
- Highly host-sensitive logic:
  - Large `case $host_os` and linker-probing branches mean behavior can diverge sharply across platforms.
  - Small toolchain changes can alter `archive_cmds`, rpath behavior, or plugin availability.
- Cross-compiling limitations:
  - Several probes fall back to `cross`/guess behavior, especially `dlopen self` and iconv correctness.
  - Native runtime checks like `gprof_cv_sys_native` only work when `host == target`.
- Plugin support is brittle by design:
  - Requires usable `dlopen` support and `dlsym`; Solaris large-file/procfs incompatibility can forcibly disable it.
- Generated-script complexity:
  - `config.status` emission is large and string-substitution heavy; patching generated `configure` directly is fragile unless regenerated from its source macros.
- Post-generation mutation:
  - The final `sed` rewrite of `Makefile`/`config.status` to prefix `$(AM_V_CCLD)` lines is a local customization point and easy to miss during regeneration.

**Study notes**
- Read this as generated Autoconf/Libtool output, not hand-maintained shell design.
- The most consequential paths in this chunk are:
  - shared library/linker selection
  - `dlopen`/plugin enablement
  - Solaris large-file exception handling
  - NLS/libiconv/libintl discovery
  - final `config.status`/`libtool` generation
- For ABI/build-tooling research, track where probe results flow into:
  - `confdefs.h` defines
  - `archive_*`/`hardcode_*` variables
  - `Makefile` conditionals and emitted `libtool` fields
