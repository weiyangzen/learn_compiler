# Research: sources/gcc/libgcc/config/rs6000/extendkftf2-sw.c

## Purpose
Implements software conversion from IEEE-128 (`TFtype`) to IBM double-double (`IBM128_TYPE`) on PowerPC systems without hardware float128 conversion support.

## Important APIs/data structures
- Exports `__extendkftf2_sw`, or aliases it to `__extendkftf2` when hardware dispatch is not used.
- Uses conversion macro `CVT_FLOAT128_TO_IBM128`.

## Control flow
- Allocates a local IBM128 result object, invokes the conversion macro, and returns the converted value.

## Dependencies
- Includes `soft-fp.h` and `quad-float128.h`.
- Must not be built with `__FLOAT128_HARDWARE__`.

## Integration points
- Provides the software side of IEEE-to-IBM128 conversion referenced by `float128-ifunc.c`.

## Risks
- The actual conversion semantics live in `quad-float128.h`; local risk is mostly build-flag misuse.

## Test/build signals
- Validate via round-tripping with `__trunctfkf2_sw` and comparing representative finite and special values.

