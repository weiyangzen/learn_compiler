# Research: sources/binutils-gdb/gold/configure

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/gold/configure`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/gold/configure/chunk-a211efabbdee-00001-of-00002_research.md` |
| 2 | 262144-445221 | `Docs/researches/chunks/sources/binutils-gdb/gold/configure/chunk-a211efabbdee-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-a211efabbdee-00001-of-00002`

## `sources/binutils-gdb/gold/configure`

Partial-view notes for chunk `chunk-a211efabbdee-00001-of-00002` only.

**Purpose**
This is the generated Autoconf `configure` script for the `gold` linker (`PACKAGE_NAME='gold'`, `PACKAGE_VERSION='0.1'`). Its role is to probe the host/build/target environment, resolve toolchain and library capabilities, and emit configuration state into `config.log`, `confdefs.h`, and later `config.status`/Makefiles. In this chunk it covers bootstrap shell portability, option parsing, core compiler/tool discovery, target selection, plugin/NLS/sysroot configuration, and a large amount of portability probing.

**Important symbols and configuration**
- Package identity and source anchor:
  - `PACKAGE_*` variables define package metadata.
  - `ac_unique_file="gold.cc"` is used to verify `srcdir`.
- Generated shell helpers:
  - `as_fn_error`, `as_fn_exit`, `as_fn_mkdir_p`, `as_fn_append`, `as_fn_arith`, plus many `ac_fn_*` compile/link/header test helpers.
  - These are Autoconf runtime primitives; they centralize error handling and feature probes.
- Core substitution/config variables:
  - `ac_subst_vars` is large and includes linker feature toggles, target flags, compiler tools, NLS, zstd/jansson/pkg-config knobs, etc.
  - `ac_user_opts` exposes user-facing switches such as `--enable-gold`, `--enable-plugins`, `--enable-relro`, `--enable-targets`, `--with-sysroot`, `--with-lib-path`, `--with-system-zlib`, `--with-zstd`, `--enable-jansson`, `--enable-threads`.
- Build/host/target canonicalization:
  - Uses `config.guess` and `config.sub`.
  - Populates `build_*`, `host_*`, `target_*`, `cross_compiling`, and `ac_tool_prefix`.
- Output config macros emitted in this chunk:
  - `TARGET_SYSTEM_ROOT`, `TARGET_SYSTEM_ROOT_RELOCATABLE`
  - `DEFAULT_LD_Z_RELRO`
  - `DEFAULT_HASH_STYLE`
  - `GOLD_DEFAULT_MACHINE`, `GOLD_DEFAULT_SIZE`, `GOLD_DEFAULT_BIG_ENDIAN`, `GOLD_DEFAULT_OSABI`
  - `LIB_PATH`
  - feature macros such as `ENABLE_PLUGINS`, `NATIVE_LINKER`, `HAVE_ICONV`, `ENABLE_NLS`, header availability macros, endian/word-size target presence macros.
- Default target conditionals:
  - Automake conditionals like `DEFAULT_TARGET_AARCH64_TRUE/FALSE`, `DEFAULT_TARGET_X86_64_TRUE/FALSE`, etc. are set from `targ_obj` after sourcing `configure.tgt`.

**Dependencies visible in the chunk**
- Build helpers/scripts:
  - `install-sh`/`install.sh`/`shtool`
  - `config.guess`, `config.sub`, `config.rpath`, `depcomp`, `missing`, `mkinstalldirs`
  - `configure.tgt` is sourced for per-target metadata.
- Required/optional toolchain tools:
  - `CC`, `CXX`, `CPP`, `YACC`, `RANLIB`, `NM`, `STRIP`, `AWK`, `GREP`, `EGREP`, `ld`
  - automake/autoconf tools: `aclocal`, `autoconf`, `automake`, `autoheader`, `makeinfo`
- Optional libraries/features detected here:
  - `dlopen`/`dlsym` via `dlfcn.h` and optionally `-ldl` for plugin support
  - `iconv` / `libiconv`
  - `gettext` / `libintl`
  - macOS CoreFoundation/CoreServices for locale/NLS integration
- Platform headers and feature macros:
  - Standard C headers plus `windows.h`, `dlfcn.h`, `minix/config.h`.

**Integration role**
- This script is the top-level configuration gate for `gold` before compilation. It determines:
  - which linker targets are built (`TARGETOBJS`, `ALL_TARGETOBJS`, default target conditionals),
  - whether the produced linker is treated as native/cross,
  - default runtime behavior compiled into `gold` such as sysroot, default library path, RELRO default, and default ELF hash style,
  - whether optional facilities such as plugins and NLS are compiled in.
- The `configure.tgt` sourcing is especially important: it translates canonical targets into implementation object files and ABI properties. This is the bridge from triplets to actual `gold` backend objects.
- The extensive compiler/linker probes also feed Automake dependency generation and portability wrappers, affecting how the rest of the tree is built rather than `gold` logic alone.

**Risks and portability concerns**
- This file is generated, not handwritten. Manual edits are fragile and likely to be overwritten by regenerating from `configure.ac`/Automake inputs.
- The script embeds many cached probe results and environment-sensitive checks; stale cache or changed environment variables can invalidate builds, which is why it explicitly errors on precious-variable drift.
- Plugin support is host-capability dependent: `--enable-plugins` hard-fails if no `dlopen`-style support is detected.
- Default behaviors are compiled in from configure-time policy:
  - RELRO defaults to enabled unless overridden.
  - Hash style defaults vary by target and exclude GNU hash on MIPS by default.
  - `LIB_PATH` and `TARGET_SYSTEM_ROOT` can materially alter linker search behavior.
- Target expansion depends on sourced `configure.tgt`; unsupported or miscanonicalized targets fail early.
- There is repeated Autoconf/Automake probe code in this chunk, which is normal for generated scripts but makes auditing harder and increases the chance of overlooking effective settings.
- NLS/libiconv/libintl detection is complex and platform-sensitive, especially around rpath injection and external library selection.

**Study notes**
- Read this as generated build logic, not project business logic. The high-signal parts for `gold` behavior are:
  - option declarations in `ac_user_opts`,
  - emitted `#define`s in `confdefs.h`,
  - target selection loop over `$target $canon_targets`,
  - plugin gating,
  - sysroot / `LIB_PATH` / default hash style / RELRO policy.
- `configure.tgt` is the key follow-up file for understanding backend selection; this chunk only shows how its outputs are consumed.
- For ABI/binary-tooling relevance, the most important outputs in this chunk are:
  - `TARGET_SYSTEM_ROOT`
  - `LIB_PATH`
  - `DEFAULT_HASH_STYLE`
  - `DEFAULT_LD_Z_RELRO`
  - `GOLD_DEFAULT_*`
  - `TARGETOBJS`
- This chunk ends mid-NLS/gettext handling, so final substitutions/output generation are not visible here.

### Chunk 2: `chunk-a211efabbdee-00002-of-00002`

## `sources/binutils-gdb/gold/configure`

This chunk is the late-stage feature-detection and output-generation half of gold’s generated `configure` script. Its purpose is to translate host/compiler/library capabilities into `confdefs.h` macros, Automake conditionals, substituted flags, fallback objects in `LIBOBJS`, and finally `config.status` plus `Makefile` targets (`Makefile`, `testsuite/Makefile`, `po/Makefile.in`).

**Important symbols and configuration flow**
- NLS/i18n: enables `ENABLE_NLS`, scans `po/*.po` and `po/*.gmo`, computes `CATALOGS`/`LINGUAS`, sets gettext-related install variables.
- ABI/platform probes:
  - `ac_cv_c_bigendian` drives `WORDS_BIGENDIAN` or `AC_APPLE_UNIVERSAL_BUILD`.
  - Native/cross conditionals: `NATIVE_LINKER_TRUE/FALSE`, `NATIVE_OR_CROSS_LINKER_TRUE/FALSE`.
  - Static-link test sets `HAVE_STATIC_TRUE/FALSE`.
- Compiler/CPU feature gates:
  - GCC version tests: `gold_cv_prog_gcc41`, `gold_cv_prog_gcc9`.
  - x86_64 medium code model: `MCMODEL_MEDIUM_TRUE/FALSE`.
  - CET / control-flow protection: `CFLAGS_CF_PROTECTION_TRUE/FALSE`.
  - `MERGE_CONSTANTS_FLAG=-fmerge-constants` when supported.
  - `RANDOM_SEED_CFLAGS=-frandom-seed=$@` for reproducible object builds.
- Threading/TLS:
  - `TLS_TRUE/FALSE` from `__thread`.
  - `STATIC_TLS_TRUE/FALSE` from glibc >= 2.4.
  - `TLS_GNU2_DIALECT_TRUE/FALSE` from `-mtls-dialect=gnu2`.
  - `TLS_DESCRIPTORS_TRUE/FALSE` from glibc >= 2.9.
  - `HAVE_OMP_SUPPORT` / `OMP_SUPPORT_TRUE/FALSE` from OpenMP `threadprivate`.
  - `ENABLE_THREADS` and `THREADS_TRUE/FALSE` from an extensive pthread probe.
- Optional libraries:
  - zstd via `pkg-config` and `libzstd >= 1.4.0` -> `HAVE_ZSTD`.
  - jansson via `pkg-config` -> `HAVE_JANSSON`; hard error if explicitly enabled but missing.
  - zlib is wired either from the in-tree sibling or system choice (`--with-system-zlib`).
- C/C++ capability macros:
  - Header/function/decl probes like `HAVE_SYS_MMAN_H`, `HAVE_PREAD`, `HAVE_FTRUNCATE`, `HAVE_FFSLL`, `HAVE_MREMAP`, `HAVE_DLFCN_H`, `HAVE_DECL_*`.
  - C++ container/header availability: `unordered_*`, `tr1/unordered_*`, `ext/hash_*`.
  - `HAVE_TR1_UNORDERED_MAP_REHASH`, `HAVE_CXX11`, `HAVE_TR1_HASH_OFF_T`, `HAVE_TEMPLATE_ATTRIBUTES`, `HAVE_STAT_ST_MTIM`, `HAVE_LC_MESSAGES`.

**Dependencies visible in this chunk**
- Toolchain/tools: `CC`, `CXX`, `CPP`, `CXXCPP`, `NM`, `sed`, `awk`, `pkg-config`, shell utilities.
- System headers/libs: `pthread.h`, `omp.h`, `features.h`, `sys/mman.h`, `dlfcn.h`, `byteswap.h`, locale APIs.
- External libraries: `libzstd`, `jansson`, zlib, pthreads, `dlopen` provider (`-ldl`/`-ldld`/none).
- Internal dependency: sources `../bfd/development.sh` to decide development-mode warning policy.

**Integration role**
- This script is the main compatibility gate for the gold linker build. It decides which code paths later C/C++ sources may compile, what fallback shims get linked (`pread`, `ftruncate`, `ffsll`, `mremap`), which warning and ABI flags Makefiles receive, whether threaded builds are enabled, and whether optional features like compressed sections or package metadata validation are compiled in.
- It also emits `config.status`, regenerates PO support files, and verifies Automake conditionals are defined, so a failed probe here blocks the whole build graph.

**Risks / sharp edges**
- Generated-script maintenance: this is Autoconf output, so direct edits are brittle unless mirrored in the upstream `configure.ac`/m4 sources.
- Cross-compilation fragility: endian detection and some link/run probes rely on compile heuristics or object grepping when executables cannot run.
- Warning-policy sensitivity: `-Werror`, Clang’s `-pthread` warning suppression, and maintainer/development toggles can turn benign toolchain differences into configure failures.
- Platform-specific pthread logic is duplicated for `threads=yes` and `threads=auto`, increasing drift risk if one block changes upstream.
- Optional dependency policy is asymmetric: zstd can be auto-disabled, but `--enable-jansson` becomes a hard configure error.
- Static and ifunc tests assume linker/libc behavior that may differ on non-glibc or constrained environments.

**Study notes**
- Treat this as generated behavior documentation, not the authoring source.
- The most consequential outputs for later code reading are `confdefs.h` macros and Automake conditionals; track those first.
- The pthread detection block is a full AX_PTHREAD-style import, including Clang quirks, Solaris/AIX special cases, and `_REENTRANT`/`_THREAD_SAFE` checks.
- The script enforces C++11 support explicitly and tests both default mode and multiple `-std=` spellings, which is a key compatibility contract for gold sources.
