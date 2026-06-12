# Research: sources/gcc/libatomic/configure.ac
## Purpose
- Drives libatomic's Autoconf configuration, selecting install layout, compiler flags, target capabilities, and generated headers before any runtime source is built.

## Important APIs/Data Structures
- Autoconf and Automake macros such as `AC_INIT`, `AC_CONFIG_HEADER`, `AM_INIT_AUTOMAKE`, `AM_ENABLE_MULTILIB`, `AC_PROG_CC`, and `AM_PROG_LIBTOOL`.
- GCC-specific helper macros including `LIBAT_ENABLE`, `GCC_WITH_TOOLEXECLIBDIR`, `GCC_AC_THREAD_MODEL`, `LIBAT_FORALL_MODES`, and the `LIBAT_HAVE_*` feature probes.
- Generated outputs and substitutions: `auto-config.h`, `toolexecdir`, `toolexeclibdir`, `XCFLAGS`, `libtool_VERSION`, and per-mode `HAVE_ATOMIC_*` symbols.

## Control Flow
- Parses runtime-library and generated-file options, canonicalizes build/host/target, then computes multilib-aware installation directories.
- Forces `CFLAGS` to exist, injects `-fno-link-libatomic` and later `-fno-sync-libcalls`, then discovers toolchain programs and target threading model.
- Sources `configure.tgt`, rejects unsupported targets, probes headers, integer modes, and atomic builtins, and emits the compile-time feature matrix consumed by the runtime sources.

## Dependencies
- Depends on the GCC build system's shared `config/*.m4` macros, `configure.tgt`, the selected compiler, assembler, libtool, and target headers such as `fenv.h`.

## Integration Points
- Supplies the `HAVE_INT*`, `HAVE_ATOMIC_*`, `FAST_ATOMIC_*`, `IFUNC_*`, and related macros that drive almost every `libatomic` source file's fallback chain.
- Controls installation paths and multilib selection used by the surrounding GCC build.

## Risks
- The script is sensitive to cross-compilation semantics; mixing up top-level target versus package host would mis-detect capabilities or install in the wrong directory.
- Incorrect probe results can force slower lock-based fallbacks or emit code that assumes unsupported atomics.
- The hard requirement that `CFLAGS` already be set is unusual and can break ad hoc configuration flows.

## Test/Build Signals
- Successful configuration produces `auto-config.h` and populated substitutions for `Makefile.in`.
- AArch64 can enable an LSE-specific warning probe, and unsupported targets fail early through `configure.tgt`.
- Presence or absence of `HAVE_FENV_H`, `HAVE_INT16`, and `HAVE_ATOMIC_*` directly changes which code paths compile in the runtime and testsuite.
