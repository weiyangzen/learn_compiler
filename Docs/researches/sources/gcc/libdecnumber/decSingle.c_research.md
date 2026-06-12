# Research: sources/gcc/libdecnumber/decSingle.c

## Purpose
This file instantiates the non-arithmetic `decSingle` API for 32-bit decimal floating-point values by binding shared code to single-format constants and names.

## Important APIs/Data Structures
The file defines format-selection macros such as `DECPMAX`, `DECEMIN`, `DECBYTES`, `DECLETS`, and next-wider format constants `DECWBYTES`, `DECWPMAX`, `DECWECONL`, `DECWBIAS`. It maps generic `decFloat*` hooks like `decFloatFromString`, `decFloatToPacked`, `decFloatGetCoefficient`, and `decFloatToWider` onto `decSingle*` names, then includes `decCommon.c` to generate the real implementations.

## Control Flow
There is no standalone function body here. Control is inherited from the shared implementation in `decCommon.c`, compiled under single-specific macro bindings. The comment explicitly notes that `decBasic.c` is not included for decimal32/`decSingle`, which matches the header’s lack of arithmetic routines.

## Dependencies
It includes `decContext.h`, `decSingle.h`, and `decNumberLocal.h`, then textually includes `decCommon.c`. It also depends on `decDouble` constants via `decSingle.h` because widening conversions target the next format up.

## Integration Points
`decSingle` is a thin convenience layer over the DPD `decimal32` backend for `decNumber` conversion plus shared common code for parsing, formatting, BCD/packed conversion, and widening to `decDouble`.

## Risks
Because behavior comes from a shared source template, subtle macro mistakes would affect all emitted functions. The explicit omission of `decBasic.c` also means users expecting arithmetic at the `decSingle` layer will not find it here; arithmetic must happen through other layers.

## Test/Build Signals
The strongest build signal is the wrapper shape itself: macro configuration plus one included shared source. Any test matrix should emphasize conversions, formatting, packing, and widening rather than arithmetic.
