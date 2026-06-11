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
