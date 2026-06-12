# Research: sources/gcc/libgcc/config/rs6000/float128-ifunc.c

## Purpose
Defines ifunc resolvers that choose between software and hardware IEEE-128 helper implementations at runtime based on CPU capabilities.

## Important APIs/data structures
- Contains resolver functions such as `__addkf3_resolve`, `__divkc3_resolve`, `__floattikf_resolve`, and `__fixkfti_resolve`.
- Uses `SW_OR_HW` and, for POWER10-only helpers, `SW_OR_HW_ISA3_1`.
- Exports many public libgcc entry points with `__attribute__((__ifunc__(...)))`.

## Control flow
- Each resolver checks `__builtin_cpu_supports` for `ieee128` or `arch_3_1` and returns the address of either the `_sw` or `_hw` implementation.
- Comparison aliases such as `__nekf2`, `__gtkf2`, and `__ltkf2` intentionally reuse the same resolver family as equality or ordering peers because their return-value conventions match.
- The file does not execute the operations itself; it only routes future calls.

## Dependencies
- Requires `FLOAT128_HW_INSNS` and must not be compiled with `__FLOAT128_HARDWARE__`.
- Includes `soft-fp.h`, `quad-float128.h`, and standard headers used by the ifunc environment.

## Integration points
- Central dispatch layer between callers and the `*_sw`, `*_hw`, and POWER10-only helpers in the surrounding float128 subsystem.

## Risks
- Resolver coverage must stay synchronized with the set of exported float128 helpers.
- CPU feature detection errors would silently select the wrong ABI implementation.

## Test/build signals
- Validation should compare symbol resolution on pre-POWER9, POWER9, and POWER10 class CPUs, plus ensure public symbols resolve to callable targets in both static and shared builds.

