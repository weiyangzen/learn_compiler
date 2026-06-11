# Research: sources/binutils-gdb/gas/configure

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/gas/configure`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/gas/configure/chunk-aa410cefc2c8-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/binutils-gdb/gas/configure/chunk-aa410cefc2c8-00002-of-00003_research.md` |
| 3 | 524288-554585 | `Docs/researches/chunks/sources/binutils-gdb/gas/configure/chunk-aa410cefc2c8-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-aa410cefc2c8-00001-of-00003`

## `sources/binutils-gdb/gas/configure`

**Purpose**
This chunk is the generated Autoconf/Automake/Libtool `configure` script for `gas 2.46.50`. It bootstraps the assembler build by normalizing shell behavior, parsing user options, probing the host/build/target toolchain, validating the build environment, and preparing substitution variables plus `confdefs.h` feature macros.

**Important symbols and configuration**
- Package identity and defaults: `PACKAGE_NAME='gas'`, `PACKAGE_VERSION='2.46.50'`, `ac_unique_file="as.h"`, default install prefixes and GNU directory layout variables.
- User-visible feature switches declared early in `ac_user_opts` and help text:
  - build toggles: `--enable-shared`, `--enable-static`, `--enable-fast-install`, `--enable-dependency-tracking`, `--enable-silent-rules`
  - gas-specific toggles: `--enable-plugins`, `--enable-targets`, `--enable-checking`, `--enable-leak-check`, `--enable-compressed-debug-sections`, `--enable-default-compressed-debug-sections-algorithm={zlib,zstd}`, `--enable-x86-tls-check`, `--enable-elf-stt-common`, `--enable-default-sframe`, `--enable-generate-build-notes`, `--enable-mips-fix-loongson3-llsc`, `--enable-x86-used-note`, `--enable-default-riscv-attribute`, `--enable-werror`, `--enable-build-warnings`
  - package deps: `--with-system-zlib`, `--with-zstd`, `--with-cpu`, `--with-libiconv-*`, `--with-libintl-*`
- Core helper functions are Autoconf-generated shell primitives such as `as_fn_error`, `as_fn_mkdir_p`, `ac_fn_c_try_compile`, `ac_fn_c_try_link`, `ac_fn_c_check_header_*`, `ac_fn_c_check_func`, and `ac_fn_c_try_run`.
- Key substitution/output variables listed in `ac_subst_vars` include toolchain programs (`CC`, `CPP`, `LD`, `AR`, `RANLIB`, `NM`, `OBJDUMP`, `LLVM_CONFIG`, `DSYMUTIL`, `LIPO`, `OTOOL*`), dependency helpers (`LIBTOOL`, `DEPDIR`, `CCDEPMODE`), optional compression deps (`ZSTD_CFLAGS`, `ZSTD_LIBS`), and gas-specific outputs such as `obj_format`, `te_file`, `target_cpu_type`, `OPCODES_LIB`.

**Dependencies visible in this chunk**
- Required auxiliary scripts/files from neighboring directories: `config.guess`, `config.sub`, `install-sh`/`install.sh`/`shtool`, `missing`, `depcomp`, `ltmain.sh`.
- External build tools probed here: shell, `make`, `awk`, `grep`/`egrep`/`fgrep`, `sed`, `cc`/`gcc`/`cl.exe`, preprocessor, `ld`, `nm` or `dumpbin`, `objdump`, `ar`, `ranlib`, `strip`, and Darwin-specific tools.
- Toolchain plugin handling is visible for LTO/plugin-capable archivers:
  - Clang path tries `LLVMgold.so` via `--print-file-name` or `llvm-config --libdir`
  - fallback probes GCC-style `liblto_plugin.so`/Windows variants and appends `--plugin ...` to `AR`/`RANLIB` when supported.

**Integration role**
- Canonicalizes `build`, `host`, and `target`, including cross-compilation detection and target-prefixed tool lookup, which is central for a cross-assembler.
- Sets baseline C compilation model: compiler existence, executable/object suffixes, C89 mode, preprocessor sanity, header presence, and feature macros like `STDC_HEADERS`, `_GNU_SOURCE`, `__EXTENSIONS__`, `HAVE_DLFCN_H`.
- Pulls in Automake and Libtool policy for shared/static libraries, PIC flags, archive creation, linker behavior, dependency generation, and platform-specific ABI/linker quirks. This is where gas inherits most host/ABI portability behavior before any package-specific Makefiles are emitted.

**Risks**
- This is generated code; manual edits are likely to be overwritten by regeneration and are hard to review because Autoconf/Libtool logic is duplicated and verbose.
- The script is intentionally strict about environment consistency: cache drift in “precious variables”, broken `rm`, unsafe whitespace/characters in paths, clock skew, or old shells can abort configuration.
- Cross-compilation inference is fragile by nature: if test executables cannot run, `cross_compiling` flips and later probes may change behavior.
- Archiver plugin detection is opportunistic; mismatched `clang`/`llvm-config`/`ar` or missing plugin support can silently disable plugin-related behavior after warning paths.
- Platform-specific linker/PIC decisions are embedded in large case statements; subtle host triplet differences can materially change shared-library behavior.

**Study notes**
- Treat this as generated output, not the source of truth for intent. For semantic changes, the corresponding `configure.ac`/Libtool macros matter more than patching this file directly.
- This chunk mostly covers generic infrastructure plus early gas option surfacing; package-specific decisions likely appear later in the file.
- When tracing a build issue, the most relevant artifacts from this script are `config.log`, `confdefs.h`, canonical triplets, and the resolved tool variables (`CC`, `LD`, `AR`, `NM`, `OBJDUMP`, `LIBTOOL`).

### Chunk 2: `chunk-aa410cefc2c8-00002-of-00003`

## `sources/binutils-gdb/gas/configure`

Partial mid/late `configure` script for GAS, largely autogenerated by Autoconf/Libtool. This chunk is where host/target-specific build behavior is concretized into `confdefs.h`, libtool variables, and `config.status` outputs. It determines whether GAS can build shared objects/plugins, how it links on many OSes, which target back ends/emulations to compile, and which optional facilities (NLS, iconv, zstd, large-file support) are enabled.

Important configuration/state:
- Libtool/linker variables: `archive_cmds`, `archive_expsym_cmds`, `whole_archive_flag_spec`, `hardcode_libdir_flag_spec`, `shlibpath_var`, `dynamic_linker`, `hardcode_action`, `enable_fast_install`, `enable_dlopen`, `enable_dlopen_self`.
- Plugin gating: `maybe_plugins`, `plugins`, `ac_cv_search_dlsym`; plugin support is allowed only if `dlopen`/`windows.h`/`dlfcn.h`-style mechanisms are found.
- Feature defaults emitted into `confdefs.h`: `ENABLE_CHECKING`, `ENABLE_LEAK_CHECK`, `DEFAULT_X86_TLS_CHECK`, `DEFAULT_GENERATE_ELF_STT_COMMON`, `DEFAULT_SFRAME`, `DEFAULT_GENERATE_BUILD_NOTES`, `DEFAULT_X86_USED_NOTE`, `DEFAULT_RISCV_ATTR`, `DEFAULT_MIPS_FIX_LOONGSON3_LLSC`, `DEFAULT_COMPRESSED_DEBUG_ALGORITHM`, plus `DEFAULT_FLAG_COMPRESS_DEBUG` when enabled.
- Target-selection state: `target_cpu_type`, `obj_format`, `te_file`, `emulations`, `EMULATIONS`, `DEFAULT_EMULATION`, `OPCODES_LIB`, `using_cgen`, and many per-ISA macros such as `DEFAULT_ARCH`, `MIPS_CPU_STRING_DEFAULT`, `DEFAULT_RISCV_ARCH_WITH_EXT`, `TARGET_BYTES_BIG_ENDIAN`.
- Tool discovery: `YACC`, `LEX`, `MSGFMT`, `XGETTEXT`, `LD`, `PKG_CONFIG`; optional libraries `LIBICONV`, `LIBINTL`, `ZSTD_LIBS`.
- Output generation: config headers/files (`config.h`, `Makefile`, `po/Makefile.in`, `.gdbinit`/`gdb.ini`) and the emitted `config.status` shell script.

Dependencies visible in this chunk:
- Shell-sourced repo files: `${srcdir}/../bfd/development.sh`, `${srcdir}/configure.tgt`, `$ac_aux_dir/config.rpath`, and optionally `../gettext/uninstalled-config.sh`.
- Target back-end file existence checks: `config/tc-${target_cpu_type}.c`, `config/obj-${obj_format}.c`, emulation objects like `config/e-*.o`, parser/lexer helpers such as `config/loongarch-parse.o`, `config/rl78-parse.o`.
- External tools/libraries: system linker/loader behavior, `pkg-config`, `libzstd >= 1.4.0`, gettext/iconv stacks, `bison`/`yacc`, `flex`/`lex`, `dump`, `objdump`, `nm`, `strip`.

Integration role:
- This is the bridge between generic build machinery and GAS’s actual compiled personality for a given host/target pair.
- It feeds `config.h` macros consumed by assembler sources and chooses which target/emulation objects get built and linked.
- It also aligns GAS with sibling binutils components: Solaris logic explicitly coordinates with in-tree GDB, opcodes linkage is enabled for most targets, and NLS/gettext handling is shared with the wider tree.

Risks and sharp edges:
- Very branch-heavy OS logic; behavior can silently diverge by host linker flavor (`with_gnu_ld`, specific `ld -v` output, ELF vs non-ELF probes).
- Several decisions are probe-sensitive and can be wrong under cross-compilation (`dlopen` self-tests, endianness, iconv behavior), sometimes falling back to guesses.
- Solaris special case disables large-file support to preserve procfs/GDB compatibility and may also disable plugins; that coupling is easy to miss.
- Target enablement is strict: missing `config/tc-*` or `config/obj-*` files abort configuration.
- Optional library enablement is asymmetric: `zstd` is auto unless forced; forced `--with-zstd=yes` becomes fatal if `pkg-config` metadata is absent.
- Generated `config.status` embeds large amounts of captured state, so local environment/toolchain differences materially affect reproducibility.

Study notes:
- Read this chunk as three layers: libtool/shared-library probing, GAS feature/target policy, then `config.status` emission.
- For target bring-up, the key path is `configure.tgt` -> `target_cpu_type`/`obj_format`/`te_file` -> existence checks -> `extra_objects`/`EMULATIONS` macros.
- For ABI/tooling behavior, the most relevant outputs are the `DEFAULT_*` macros and the selected emulation/object-format objects.
- Because this is generated code, upstream intent is usually easier to understand by mapping these blocks back to Autoconf/libtool macros and `configure.tgt`, but this chunk still shows the effective runtime logic that actually governs builds.

### Chunk 3: `chunk-aa410cefc2c8-00003-of-00003`

## `sources/binutils-gdb/gas/configure`

Partial tail of an Autoconf-generated `configure` script. This chunk is the handoff from `configure` into `config.status` generation and post-processing, plus GAS-specific generated-header setup.

Purpose:
- Finalizes configured outputs for multiple `config.status` modes: config headers (`:H`), depfile bootstrapping, libtool script emission, gettext PO makefile setup, and GAS target header shims.
- Runs `config.status`, reopens `config.log`, warns on unrecognized options, and conditionally rewrites `config.status` and `Makefile` to tweak linker-command verbosity lines.

Important symbols and configuration:
- Generic Autoconf state: `ac_file`, `ac_mode`, `config_headers`, `CONFIG_FILES`, `CONFIG_STATUS`, `ac_tmp`, `as_fn_error`, `as_fn_mkdir_p`, `ac_given_srcdir`, `srcdir`.
- Libtool configuration payload: many `lt_*` variables are serialized into the generated libtool script, including toolchain selectors (`LTCC`, `CC`, `LD`, `AR`, `NM`, `OBJDUMP`), library policy (`enable_shared`, `enable_static`, `pic_mode`, `hardcode_*`, `runpath_var`, `shlibpath_var`), and symbol/export plumbing (`global_symbol_pipe`, `export_symbols_cmds`, `archive_cmds`).
- GAS-specific output variables:
  - `target_cpu_type` -> `targ-cpu.h`, `itbl-cpu.h`
  - `obj_format` -> `obj-format.h`
  - `te_file` -> `targ-env.h`
  - `cgen_cpu_prefix` -> optional `cgen-desc.h`
- Gettext/PO path derives `ALL_LINGUAS`, `POFILES`, `GMOFILES`, `CATALOGS`, `LINGUAS`, and regenerates `po/Makefile`-style outputs from `POTFILES.in`, `LINGUAS`, `Makevars`, and `Rules-*`.

Dependencies visible in this chunk:
- Heavy shell-tool dependence: `sed`, `awk`, `diff`, `grep`, `expr`, `mv`, `cp`, `rm`, `chmod`, `touch`, `hostname`/`uname`.
- Libtool auxiliary input: `$ac_aux_dir/ltmain.sh`.
- Build-system inputs parsed as text rather than executed: Automake-generated `Makefile.in`/`Makefile`, `POTFILES.in`, `LINGUAS`, `Makevars`, `Rules-*`.
- The depfile bootstrap path reads `DEPDIR`, `am__include`, `am__quote` directly from generated makefiles and creates dummy dependency files.

Integration role:
- This is the generated-build glue that converts configure-time decisions into executable build artifacts.
- The `default` branch is especially relevant to GAS: it creates include indirection headers that select target CPU, object format, target environment, and instruction-table headers without editing source includes elsewhere.
- The libtool branch writes a project-local `libtool` script, so later compile/link steps inherit the detected platform ABI/linker behavior.

Risks and fragility:
- Very text-parsing driven: many behaviors depend on exact `Makefile`/Automake formatting and sed regexes.
- Uses `eval` on `CONFIG_FILES` and on generated variable assignments; normal for Autoconf, but brittle if inputs are malformed.
- End-of-script post-processing assumes `touch --reference` support before patching `config.status` and `Makefile`; behavior is guarded, but the tweak is platform-sensitive.
- The final `sed` injection into `config.status`/`Makefile` is a local customization layered atop generated files, so regenerating `configure` may overwrite or complicate that behavior.
- Datarootdir warning logic suggests this script checks generated output for undefined substitution references, which can surface template/config drift late.

Study notes:
- Treat this as generated infrastructure, but the GAS-specific `default`:C block is the highest-signal project logic in the chunk.
- If tracing target selection bugs, follow the emitted shim headers first; they determine which `tc-*`, `obj-*`, `te-*`, and `itbl-*` headers the assembler build actually sees.
- If diagnosing link/runtime issues, inspect the libtool variable serialization here together with the emitted `libtool` script.
- If build noise or command-prefix behavior matters, the final `sed` rewrite of `Makefile`/`config.status` is the relevant local customization.
