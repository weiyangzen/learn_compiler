# Research: sources/gcc/libdecnumber/decRound.c

## Purpose
This file implements a minimal internal rounding-mode adapter used for testing decimal floating-point support in libgcc. It is explicitly described as insufficient for general application use.

## Important APIs/Data Structures
The file defines an internal static `enum rounding __dfp_rounding_mode` and exposes `__dfp_set_round`, `__dfp_get_round`, and `__decGetRound`. It also defines local FE-style integer constants `FE_DEC_DOWNWARD`, `FE_DEC_TONEAREST`, `FE_DEC_TONEARESTFROMZERO`, `FE_DEC_TOWARDZERO`, and `FE_DEC_UPWARD`.

## Control Flow
`__dfp_set_round` maps an incoming integer mode to a `decContext` rounding enum via a switch and falls back to `DEC_ROUND_HALF_EVEN` on invalid input. `__dfp_get_round` performs the reverse mapping from the stored enum back to FE-style integers, returning `-1` only for impossible internal states. `__decGetRound` is a straight accessor for the stored enum.

## Dependencies
It includes `dconfig.h`, `decContext.h`, and `decRound.h`. The enum values it stores come from the rounding definitions in `decContext.h`.

## Integration Points
`decRound.h` exposes the functions and the `DFP_INIT_ROUNDMODE` macro. Other decimal-float code can use `__decGetRound` to initialize operation-local rounding behavior during testing.

## Risks
The implementation is process-global and unsynchronized, so concurrent callers would share one mutable rounding state. The file also deliberately avoids assertions inside libgcc, so invalid inputs silently reset to half-even instead of trapping.

## Test/Build Signals
The main signals are the explicit switch mappings in both directions and the documented “testing support only” comment. Good tests here are round-trip mode conversions and invalid-mode fallback behavior.
