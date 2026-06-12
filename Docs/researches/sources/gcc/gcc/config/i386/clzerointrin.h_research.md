# Research: sources/gcc/gcc/config/i386/clzerointrin.h

## Purpose
Exposes the AMD `CLZERO` intrinsic, which zeros an entire cache line associated with the supplied address.

## Important APIs/Data Structures
- `_mm_clzero(void *)`
- Builtin `__builtin_ia32_clzero`
- Feature gate: `#pragma GCC target("clzero")`

## Control Flow
The header optionally enables `clzero`, defines a single inline wrapper, and restores the prior target state.

## Dependencies
Depends on the surrounding x86 intrinsic type environment and backend support for the `clzero` builtin.

## Integration Points
This is a scalar cache-management intrinsic used mostly on AMD-oriented low-level code paths. It complements the feature bit definitions in `cpuid.h`.

## Risks
The operation is platform-specific and easy to misuse if callers assume portable cache-line semantics. The wrapper also offers no alignment or availability checking.

## Test/Build Signals
Compile tests should validate feature gating and availability. Assembly tests should confirm direct `clzero` emission.
