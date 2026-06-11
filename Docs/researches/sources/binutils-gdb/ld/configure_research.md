# Research: sources/binutils-gdb/ld/configure

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/ld/configure`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/ld/configure/chunk-8c4b9a2f5d3e-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/binutils-gdb/ld/configure/chunk-8c4b9a2f5d3e-00002-of-00003_research.md` |
| 3 | 524288-679183 | `Docs/researches/chunks/sources/binutils-gdb/ld/configure/chunk-8c4b9a2f5d3e-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-8c4b9a2f5d3e-00001-of-00003`

## `sources/binutils-gdb/ld/configure` (chunk 1/3)

**Purpose**
This is the generated Autoconf `configure` script for `ld 2.46.50`. In the visible chunk it bootstraps a portable shell environment, parses user/configuration options, validates the source/build tree, detects host/build/target triples, probes C/C++ toolchains and binary utilities, and initializes Automake/Libtool state that will later drive `config.status`, Makefiles, and linker feature selection.

**Important symbols and configuration**
- Package identity is fixed early via `PACKAGE_NAME='ld'`, `PACKAGE_VERSION='2.46.50'`, `ac_unique_file="ldmain.c"`.
- Core shell helpers are the generated `as_fn_*` functions (`as_fn_error`, `as_fn_mkdir_p`, `as_fn_append`, etc.) plus Autoconf test helpers like `ac_fn_c_try_compile`, `ac_fn_c_try_link`, `ac_fn_c_check_header_*`, `ac_fn_c_check_func`.
- `ac_subst_vars` is the main substitution surface for generated Makefiles; visible entries show this script controls linker emulations, lib paths, `ENABLE_LIBCTF`, `JANSSON_*`, `ZSTD_*`, `LLVM_CONFIG`, `OBJDUMP`, `NM`, `AR`, `RANLIB`, `DSYMUTIL`, `LIPO`, `OTOOL`, and many install/build variables.
- `ac_user_opts` exposes the user-facing feature matrix. Visible flags include linker-policy defaults like `--enable-relro`, `--enable-separate-code`, `--enable-rosegment`, `--enable-mark-plt`, `--enable-warn-rwx-segments`, `--enable-default-hash-style`, plus component toggles such as `--enable-gold`, `--enable-libctf`, `--enable-jansson`, `--with-zstd`, `--with-system-zlib`, `--with-sysroot`, `--with-lib-path`.
- The script emits `confdefs.h` package macros and feature-test macros such as `_GNU_SOURCE`, `_ALL_SOURCE`, `_POSIX_PTHREAD_SEMANTICS`, `_TANDEM_SOURCE`, and conditionally `__EXTENSIONS__`, which affect later compile-time ABI/API visibility.

**Dependencies visible in this chunk**
- Shell/runtime utilities: `sed`, `grep`/`egrep`/`fgrep`, `expr`, `basename`, `dirname`, `mkdir`, `rm`, `ln`, `awk`, `make`, `file`, `hostname`, `uname`.
- Build helpers from adjacent source dirs: `config.guess`, `config.sub`, `install-sh`, `missing`, `depcomp`, `ltmain.sh`.
- Toolchain programs: `CC`, `CXX`, `CPP`, `pkg-config`, `ld`, `nm`, `objdump`, `ar`, `ranlib`, `strip`, and on Darwin `dsymutil`, `nmedit`, `lipo`, `otool`, `otool64`.
- It also probes LLVM/Clang plugin support through `llvm-config`, `LLVMgold.so`, and `liblto_plugin.so`/related plugins for `ar`/`ranlib` integration.

**Integration role**
- This script is the policy and compatibility gateway between the raw source tree and the final `ld` build. It canonicalizes `build/host/target`, decides whether the build is native or cross, chooses the compiler/preprocessor/linker/nm interfaces, and sets Libtool behavior for static/shared archives and dependency tracking.
- It contains many platform-specific linker/tool decisions that are ABI-relevant: e.g. choosing `LD` emulation flags on Linux/IRIX/Solaris variants, deciding whether `ld` is GNU ld, selecting reload flags, checking dependent-library recognition methods, and configuring LTO plugin arguments for `ar`/`ranlib`.
- The visible Darwin logic also affects binary layout/tooling by testing `-single_module`, `-exported_symbols_list`, and `-force_load`.

**Risks / caveats**
- This is generated code; manual edits are fragile because they will be overwritten by Autoconf/Libtool regeneration.
- Behavior is highly environment-sensitive: cached values, path order, shell quirks, broken vendor tools, and whitespace/unsafe characters in paths can all change outcomes.
- The script intentionally aborts on many “hostile” conditions: bad `rm`, bad `ls -t`, unsafe directory names, missing modern shell behavior, changed precious variables, missing `install-sh`, non-working preprocessor/compiler.
- There is visible duplication from macro expansion (for example repeated silent-rules and tool-detection blocks); that is normal for generated `configure` but makes auditing harder.

**Study notes**
- Read it in phases rather than linearly:
  1. Shell portability bootstrap and helper functions.
  2. Option parsing/help text.
  3. Cache/log/confdefs initialization.
  4. Build/host/target canonicalization.
  5. Compiler/preprocessor/tool probing.
  6. Libtool and platform-specific linker/archive logic.
- For source-of-truth behavior, focus less on the repetitive probe scaffolding and more on:
  - `ac_user_opts`
  - `ac_subst_vars`
  - platform `case $host_os` / `case $target`
  - tool-selection decisions for `LD`, `NM`, `AR`, `RANLIB`, `OBJDUMP`
  - plugin and shared-library handling branches
- Since this is only chunk 1/3, later feature tests and final substitutions/output generation are not yet visible.

### Chunk 2: `chunk-8c4b9a2f5d3e-00002-of-00003`

## `sources/binutils-gdb/ld/configure` (chunk view)

**Purpose**
This chunk is the libtool/autoconf-heavy middle of `ld`’s generated `configure` script. It decides how the host compiler and linker build PIC objects, static objects, shared libraries, and loadable modules for both C and C++, then layers `ld`-specific feature toggles on top: plugins, large-file support, sysroot, gold/libctf/jansson options, ELF security defaults, warnings, and NLS tooling.

**Important symbols and configuration**
- Libtool C probes:
  - `lt_prog_compiler_wl`, `lt_prog_compiler_pic`, `lt_prog_compiler_static`
  - `archive_cmds`, `archive_expsym_cmds`, `module_cmds`
  - `hardcode_*`, `runpath_var`, `shlibpath_var`, `whole_archive_flag_spec`
  - cached results like `lt_cv_prog_compiler_pic_works`, `lt_cv_prog_compiler_c_o`, `lt_cv_archive_cmds_need_lc`
- Libtool C++ mirrors:
  - same variables with `_CXX` suffix, plus `predep_objects_CXX`, `postdep_objects_CXX`, `postdeps_CXX`
- Dynamic loading / plugin gating:
  - `lt_cv_dlopen`, `lt_cv_dlopen_self`, `plugins`, `maybe_plugins`
  - plugin enablement depends on `dlfcn.h` or `windows.h`, `dlsym`, and working `dlopen`-style support
- `ld` feature defaults and knobs:
  - `enable_gold`, `installed_linker`
  - `got_handling` -> `GOT_HANDLING_DEFAULT`
  - compressed debug sections, new dtags, `-z relro`, textrel checks, separate-code, rosegment, mark-plt, GNU TLS tag options, memory-seal
  - execstack / RWX segment warning/error defaults
  - default hash style (`sysv` / `gnu` / `both`)
  - `enable_initfini_array`, `enable_libctf`, optional `jansson`
- Build environment / headers:
  - `ENABLE_CHECKING`, `HAVE_BFD64`, `TARGET_SYSTEM_ROOT_DEFINE`, `HAVE_LC_MESSAGES`
  - `WARN_CFLAGS`, `WARN_CFLAGS_FOR_BUILD`, `NO_WERROR`

**Dependencies visible in this chunk**
- External scripts: `${srcdir}/../bfd/development.sh`, `config.rpath`
- Tools: `sed`, `awk`, `grep`/`egrep`, `nm`, `objdump`, `dump`, `pkg-config`, `msgfmt`, `gmsgfmt`, `xgettext`, `msgmerge`, `strip`
- Headers/libs probed: `dlfcn.h`, `windows.h`, `sys/procfs.h`, `bfd.h`, `locale.h`, `-ldl`, `-ldld`, `-lsvld`, optional `jansson`
- Host filesystem/runtime inputs: `/etc/ld.so.conf`, linker `--help`/`-v`, compiler `-print-search-dirs`

**Integration role**
- Produces the host-specific library/linking model that `ld`’s build will use.
- Controls whether shared libraries and plugins are even possible on the build host.
- Emits config defines and libtool behavior that affect ABI-sensitive outputs: SONAME naming, RUNPATH/RPATH policy, symbol export rules, PIC, default linker hardening/compression behavior, and sysroot semantics.
- Bridges generic libtool probing with `ld`-specific policy choices like `--enable-gold`, `--enable-got`, compressed debug defaults, and optional JSON metadata support via `jansson`.

**Risks / sharp edges**
- Highly environment-sensitive: results depend on host compiler, linker flavor/version, headers, installed tools, and even `/etc/ld.so.conf`.
- Large cross-platform case matrix is fragile; many branches are legacy OS/compiler special cases and can silently bit-rot.
- Duplicate probe blocks are intentional in places (C vs C++ libtool tags) but make the script hard to audit.
- Cross-compiling is only partially handled; some tests degrade to cached/assumed behavior or skip runtime validation.
- Solaris-specific procfs vs large-file logic can disable plugins when GDB-in-tree and native procfs compatibility conflicts.
- If `--enable-jansson` is used and pkg-config/link checks fail, configure hard-errors.
- Shared-library defaults here materially affect ABI/runtime behavior, especially SONAMEs, RPATH/RUNPATH, exported symbols, and `-z` hardening defaults.

**Study notes**
- Read this as generated logic, not hand-maintained shell style; patterns repeat because libtool expands separate C and C++ “tag” machinery.
- The first major half configures C/shared-library mechanics; later sections repeat the same structure for C++ with `_CXX` variables.
- For `ld`-specific research, the highest-signal parts are the later option handlers: `--with-sysroot`, `--enable-gold`, `--enable-got`, hash-style defaults, hardening toggles, `--enable-libctf`, optional `jansson`, and warning policy setup.
- ABI-relevant outputs to track from this chunk: `library_names_spec`, `soname_spec`, `shrext_cmds`, `hardcode_libdir_flag_spec`, `dynamic_linker`, and the default ELF policy macros/config settings.

### Chunk 3: `chunk-8c4b9a2f5d3e-00003-of-00003`

## `sources/binutils-gdb/ld/configure`

Partial-view notes for the late `configure` phase of GNU `ld`'s generated Autoconf script.

- **Purpose**
  - Resolves internationalization and charset dependencies (`iconv`, `libintl`, gettext/NLS), optional hashing/compression support (`xxhash`, `zstd`), parser tool availability (`yacc`, `lex`), host capability macros, linker default-policy macros, target emulation lists, and finally emits `config.status`, `libtool`, `Makefile`, and `po/Makefile.in`.
  - This chunk is where generic probe results become concrete build-time defines and link flags for `ld`.

- **Important symbols / configuration**
  - `LIBICONV`, `LTLIBICONV`: assembled link flags for `iconv`, including `-L`, `-l`, and rpath handling.
  - `LIBINTL`, `LTLIBINTL`, `INCINTL`: analogous flags/includes for external `libintl`.
  - `USE_NLS`, `ENABLE_NLS`, `HAVE_GETTEXT`, `HAVE_DCGETTEXT`, `POSUB=po`: govern whether message catalog support is compiled and whether the `po/` subtree participates.
  - `gt_use_preinstalled_gnugettext`, `gt_func_gnugettext_libc`, `gt_func_gnugettext_libintl`: decide whether gettext comes from libc, external `libintl`, or bundled intl sources.
  - `INTL_MACOSX_LIBS`: adds CoreFoundation/CoreServices when macOS locale APIs are available.
  - `WITH_XXHASH`, `HAVE_ZSTD`: optional feature defines; xxhash is compile-tested directly, zstd is found via `pkg-config`.
  - `EMUL`, `all_emuls`, `EMULATION_OFILES`, `EMULATION_LIBPATH`, `TDIRS`: build the set of linker emulation backends from `configure.tgt`, `configure.host`, and `bfd/config.bfd`.
  - `DEFAULT_*` macros such as `DEFAULT_NEW_DTAGS`, `DEFAULT_LD_Z_RELRO`, `DEFAULT_LD_TEXTREL_CHECK`, `DEFAULT_LD_WARN_RWX_SEGMENTS`, `DEFAULT_EMIT_GNU_HASH`: encode policy defaults into `confdefs.h` for the linker binary.
  - `TESTBFDLIB`, `TESTCTFLIB`, `TESTSFRAMELIB`: choose shared-vs-static test link inputs based on `enable_static`.
  - `EXTRA_SHLIB_EXTENSION`: target-vendor/OS-specific extra shared-library suffix (`.sl` for HP, `.a` for LynxOS).

- **Dependencies visible in this chunk**
  - System/framework deps: macOS `CoreFoundation`, `CoreServices`; `dlopen` from libc or `-ldl`; mmap/page-size APIs; standard POSIX headers/functions.
  - I18n deps: `libintl.h`, gettext symbols, `iconv.h`, external `libiconv`.
  - Compression/debug-section deps: in-tree zlib by default, optional system zlib, optional `libzstd >= 1.4.0`.
  - Build tools: `bison`/`byacc`, `flex`/`lex`, `pkg-config`.
  - Internal scripts/config: `${srcdir}/configure.host`, `${srcdir}/configure.tgt`, `${srcdir}/../bfd/config.bfd`, `${srcdir}/emulparams/*.sh`, `po/` catalog files.

- **Integration role**
  - Produces the macro/flag surface that later C sources consume through `config.h`.
  - Determines which linker emulation object files are compiled/linked, so it directly shapes ABI/target coverage of the final `ld`.
  - Controls whether compressed debug section support and external charset/i18n libraries are linked into the executable.
  - Generates `config.status` and `libtool`, so it is also the handoff point from probe logic to reproducible file generation.

- **Risks / fragile points**
  - This is generated shell code with large amounts of duplicated lib-search/rpath logic; manual edits are high-risk unless mirrored back to the Autoconf input.
  - Cross-compiling paths sometimes fall back to guesses (`iconv` behavior, `mmap`), so feature detection can be conservative or inaccurate on non-native builds.
  - `libintl`/`iconv` resolution is order-sensitive; wrong `LDFLAGS`, `CPPFLAGS`, or `.la` dependency propagation can silently change which library instance is used.
  - Target emulation discovery depends on sourced shell fragments (`configure.tgt`, `emulparams/*.sh`); unexpected shell-side variable leakage can affect later targets in the loop.
  - `zstd` detection hard-depends on usable `pkg-config` metadata when `--with-zstd=yes` is requested.
  - The script rewrites `config.status` and even patches `Makefile` command lines at the end; downstream tooling that assumes pristine Autoconf output may be surprised.

- **Study notes**
  - Treat the repeated `LIBINTL`/`LIBICONV` assembly loops as the core library-resolution pattern: search dirs, prefer shared/static depending on policy, add rpaths, then recurse through `.la` dependencies.
  - For NLS behavior, follow this decision chain: `USE_NLS` -> probe gettext in libc -> probe `iconv` -> probe external `libintl` -> maybe add macOS frameworks -> define `ENABLE_NLS`.
  - For target coverage, the key control flow is the `for targ_alias in ...` loop plus sourced `configure.tgt`/`bfd/config.bfd`; that is where enabled emulations and libpaths become build variables.
  - For linker default behavior, the important output is not the shell variables themselves but the emitted `#define DEFAULT_*` lines in `confdefs.h`.
  - Because this is only the final chunk, earlier option parsing and variable initialization are not visible here; interpret these notes as downstream consumption of previously established configure options.
