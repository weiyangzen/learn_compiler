# Research: sources/gcc/config/cet.m4

## Purpose
`cet.m4` contains configure probes for Intel CET enablement in GCC host and target libraries.

## Important APIs/data structures
It defines `GCC_CET_FLAGS` and `GCC_CET_HOST_FLAGS`. Important state includes `enable_cet`, `may_have_cet`, temporary `CFLAGS`/`LDFLAGS` saves, and caller-provided shell variables that receive the chosen flags.

## Control flow
Both macros start by invoking `GCC_ENABLE(cet, auto, ...)`. `GCC_CET_FLAGS` checks target-library CET support only on x86 Linux hosts, probing `-fcf-protection` and the `setssbsy` instruction. `GCC_CET_HOST_FLAGS` is more complex: it validates compiler/assembler support, tests linker flags `-Wl,-z,ibt,-z,shstk`, and when not cross compiling, runs small executables to determine whether the host itself enforces CET. If the host is CET-enabled but configuration disabled CET, it errors out. Successful probes return `-fcf-protection -mshstk` for target libraries or `-fcf-protection` for host libraries.

## Dependencies
It depends on Autoconf compile/link/run tests, x86 Linux semantics, and CET-aware compiler, assembler, linker, and runtime support.

## Integration points
Generated configure scripts use these macros to derive host or target CFLAGS for CET-enabled builds and bootstraps.

## Risks
Runtime probes make host behavior significant, and cross-compiling weakens detection fidelity. The host macro also encodes bootstrap-stage exceptions, so stage-sensitive behavior is easy to misread.

## Test/build signals
Signals include configure output `checking for CET support`, emitted errors for unsupported `--enable-cet`, and resulting stage/library flags containing `-fcf-protection` and optionally `-mshstk`.
