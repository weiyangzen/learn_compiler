# Research: sources/binutils-gdb/opcodes/configure

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/opcodes/configure`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/opcodes/configure/chunk-c87952286745-00001-of-00002_research.md` |
| 2 | 262144-507889 | `Docs/researches/chunks/sources/binutils-gdb/opcodes/configure/chunk-c87952286745-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-c87952286745-00001-of-00002`

## `sources/binutils-gdb/opcodes/configure`

- **Purpose:** Generated `configure` script for `opcodes 2.46.50` (`GNU Autoconf 2.69`) that probes the host/build/target environment and materializes make/config state for the `opcodes` subproject. This chunk covers bootstrap shell compatibility, option parsing, cache/log handling, compiler/tool discovery, Automake/Libtool setup, and the start of platform-specific shared-library logic.

- **Important symbols/configuration:**
  - Package identity: `PACKAGE_NAME/PACKAGE_TARNAME/PACKAGE_VERSION/PACKAGE_STRING`, `VERSION`, `PACKAGE`.
  - Source anchor: `ac_unique_file="z8k-dis.c"` is the existence check used to validate `srcdir`.
  - User-facing options are enumerated in `ac_user_opts`, including `enable_shared`, `enable_static`, `enable_werror`, `enable_build_warnings`, `enable_install_libbfd`, `enable_nls`, `enable_rpath`, `enable_cgen_maint`, and libiconv/libintl knobs.
  - Substitution surface is large (`ac_subst_vars`), notably `BFD_MACHINES`, `archdefs`, `BUILD_LIBS`, `SHARED_LIBADD`, `WARN_CFLAGS`, `bfdincludedir`, `bfdlibdir`, `LLVM_CONFIG`, `OBJDUMP`, `NM`, `AR`, `RANLIB`, `LIBTOOL`, `MKDIR_P`, `CC`, `CPPFLAGS`, `LDFLAGS`, `CFLAGS`.
  - Cross-triplet canonicalization uses `config.guess`/`config.sub` to derive `build_*`, `host_*`, `target_*`, and `ac_tool_prefix`.
  - Generated probe helpers include `as_fn_*` shell utilities and `ac_fn_c_try_compile`, `ac_fn_c_try_cpp`, `ac_fn_c_try_link`, `ac_fn_c_try_run`, `ac_fn_c_check_header_*`, `ac_fn_c_check_func`, `ac_fn_c_check_decl`.

- **Dependencies visible in this chunk:**
  - Core shell tools: `sh`, `sed`, `expr`, `grep`, `egrep`, `fgrep`, `awk`, `mkdir`, `rm`, `ln`, `cp`, `mv`, `file`, `basename`, `dirname`, `hostname`, `uname`.
  - GNU build helpers: `install-sh`/`install.sh`/`shtool`, `config.guess`, `config.sub`, `missing`, `depcomp`, `ltmain.sh`.
  - Toolchain programs: `CC`, `CPP`, `LD`, `AR`, `RANLIB`, `NM`, `OBJDUMP`, `STRIP`, optional `DUMPBIN`, `LLVM_CONFIG`, Darwin tools (`DSYMUTIL`, `NMEDIT`, `LIPO`, `OTOOL`, `OTOOL64`).
  - The script emits and consumes `config.log`, `confdefs.h`, cache files, and many `conftest*` probe artifacts.

- **Integration role:**
  - This is the entrypoint that converts host/toolchain facts into make-time variables and preprocessor defines consumed by the rest of the `opcodes` build.
  - It bridges Autoconf, Automake, and Libtool layers: compiler sanity checks, dependency tracking, install helpers, shared/static library policy, PIC/static flags, linker flavor detection, and archive plugin support for LTO/LLVM/gold.
  - ABI/binary-tooling relevance is high: the chunk chooses canonical target triples, linker/archiver/nm/objdump paths, PIC flags, `AR_FLAGS`, archive postprocessing, and shared-library capability rules per OS.

- **Risks / sharp edges:**
  - This is generated code; direct edits are fragile and likely overwritten by Autoconf/Automake/Libtool regeneration.
  - Strong environment sensitivity: `PATH`, cached `CC/CFLAGS/LDFLAGS/CPPFLAGS/LIBS`, `CONFIG_SHELL`, `CONFIG_SITE`, and whitespace in paths can change outcomes or abort configuration.
  - The script explicitly rejects some “unsafe” directory names and stale source-tree state (`source directory already configured`), which can surprise reproducibility/debugging efforts.
  - Tool discovery mutates behavior in subtle ways, e.g. adding plugin options to `AR`/`RANLIB`, wrapping `CC` with `compile`, or downgrading to fallback utilities when probes fail.
  - Repeated/near-duplicate probe blocks are present because Libtool/Automake macros expand inline; debugging usually requires tracing the variable names rather than reading linearly.
  - This chunk ends mid-platform linker logic, so final shared-library command selection is incomplete in the provided view.

- **Study notes:**
  - Read it as macro-expanded layers, not hand-written shell: bootstrap shell portability first, then Autoconf argument/cache machinery, then Automake sanity/dependency logic, then Libtool platform/linker logic.
  - High-signal checkpoints in this chunk are: `ac_user_opts`, `ac_subst_vars`, triplet canonicalization, compiler/preprocessor checks, `enable_shared/static/fast_install/with_pic`, `plugin_option` handling, and the start of `archive_cmds`/PIC/shared-linker setup.
  - For repository research, treat this file as build-system output that documents supported platforms and toolchain assumptions more than original project intent.

### Chunk 2: `chunk-c87952286745-00002-of-00002`

## `sources/binutils-gdb/opcodes/configure`

This chunk is the back half of the generated `configure` script for `opcodes`. Its job is to translate host/target/build traits into concrete libtool settings, optional library dependencies, warning policy, i18n support, selected opcode/disassembler objects, and finally a generated `config.status`/`libtool` pair.

Purpose and integration role:
- Finalizes shared-library behavior for many host OS/linker combinations by filling libtool variables such as `archive_cmds`, `archive_expsym_cmds`, `hardcode_libdir_flag_spec`, `dynamic_linker`, `shlibpath_var`, and `version_type`.
- Detects runtime loading support (`dlopen`, `shl_load`, `dld_link`) and whether executables can `dlopen` themselves, which affects libtool wrapper behavior.
- Sets project policy knobs for warnings, `--enable-checking`, maintainer mode, NLS/gettext/iconv, `libbfd` installation, and shared/static build defaults.
- Computes target-dependent opcode/disassembler object lists (`BFD_MACHINES`) from selected BFD architectures, which is the main build-product selection logic visible in this chunk.
- Emits `Makefile`, `config.h`, `po/Makefile.in`, `config.status`, and a configured `libtool` script.

Important symbols and configuration:
- Libtool/shared-link core: `archive_cmds`, `archive_expsym_cmds`, `module_cmds`, `whole_archive_flag_spec`, `allow_undefined_flag`, `no_undefined_flag`, `hardcode_action`, `enable_fast_install`, `can_build_shared`.
- Dynamic loading: `enable_dlopen`, `enable_dlopen_self`, `enable_dlopen_self_static`, `lt_cv_dlopen`, `lt_cv_dlopen_libs`.
- Warning policy: `GCC_WARN_CFLAGS`, `GCC_WARN_CFLAGS_FOR_BUILD`, `WARN_WRITE_STRINGS`, `ERROR_ON_WARNING`, `WARN_CFLAGS`, `WARN_CFLAGS_FOR_BUILD`, with defaults influenced by `development.sh`, GCC/Clang detection, and `--enable-werror` / `--enable-build-warnings`.
- NLS/i18n: `USE_NLS`, `LIBINTL`, `LTLIBINTL`, `LIBICONV`, `LTLIBICONV`, `INCINTL`, `INCICONV`, `INTL_MACOSX_LIBS`, `POSUB`, `CATALOGS`, `LINGUAS`.
- Build/install layout: `install_libbfd_p`, `bfdlibdir`, `bfdincludedir`, `CC_FOR_BUILD`, `EXEEXT_FOR_BUILD`, `have_64_bit_bfd`.
- Target object selection: `enable_targets`, `canon_targets`, `selarchs`, `using_cgen`, `cgen_files`, `archdefs`, `BFD_MACHINES`.

Dependencies visible here:
- Shells out heavily to toolchain utilities: `CC`, `LD`, `NM`, `OBJDUMP`, `AR`, `RANLIB`, `STRIP`, `dump`, `msgfmt`, `xgettext`, `msgmerge`.
- Sources sibling configuration fragments: `../bfd/development.sh`, `../bfd/configure.host`, `../bfd/config.bfd`, and `config.rpath`.
- Depends on generated/test headers and scripts such as `confdefs.h`, `config.in`, `ltmain.sh`, and `../gettext/uninstalled-config.sh` if present.
- NLS/iconv probing links against `libintl`, `libiconv`, CoreFoundation/CoreServices on Darwin, and optionally `libdl`, `libdld`, `libsvld`, `libm`.

Risks and sharp edges:
- This is generated Autoconf/Libtool output, so direct edits are fragile and likely overwritten by regeneration.
- Many branches rely on compile/link/run probes; cross-compiling often falls back to guesses (`iconv` behavior, self-`dlopen`), which can silently skew feature flags.
- Host-specific linker logic is large and brittle; small toolchain differences can flip `can_build_shared`, rpath handling, or exported-symbol behavior.
- The `BFD_MACHINES` selection is driven by target canonicalization and BFD metadata; bad `--enable-targets` input or stale `config.bfd` mappings would alter which opcode backends build.
- The tail-end postprocessing that rewrites `Makefile` and `config.status` is a local patch/hack layer on top of generated output, so regen stability is a study point.

Study notes:
- Treat this as a generated orchestration layer, not hand-maintained project logic.
- For opcodes-specific behavior, the highest-signal parts in this chunk are the warning policy section, shared-library dependency assembly (`SHARED_LIBADD`, `SHARED_LDFLAGS`, `LIBM`), and the architecture-to-object mapping that fills `BFD_MACHINES`.
- The `using_cgen` toggle shows which targets pull in CGEN support objects (`cgen-opc.lo`, `cgen-asm.lo`, `cgen-dis.lo`, `cgen-bitset.lo`).
- If researching ABI/build behavior, focus on the emitted libtool variables and the `BFD_MACHINES`/`archdefs` construction rather than the many generic host probes.
