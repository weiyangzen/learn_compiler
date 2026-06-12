# Research: sources/gcc/libdecnumber/decPacked.c

## Purpose
This file implements conversion between `decNumber` and packed BCD decimal byte arrays with explicit sign nibbles and external scale. It is the bridge for classic packed-decimal interchange, separate from DPD-based IEEE decimal encodings.

## Important APIs/Data Structures
The two exported routines are `decPackedFromNumber` and `decPackedToNumber`. Both operate on raw `uByte *` buffers, `Int` lengths, and a `decNumber *`. The implementation uses `Unit`, `DECPOWERS`, `DECDPUN`, and sign nibble constants from `decPacked.h`.

## Control Flow
`decPackedFromNumber` validates length and rejects special values, derives the sign nibble and scale, then walks the `decNumber` coefficient from least-significant units toward the most-significant side while emitting right-aligned packed digits. `decPackedToNumber` zero-initializes the target, validates the terminal sign nibble, skips leading zero bytes to derive actual precision, checks exponent range using the incoming scale, and then decodes alternating left/right nibbles into base-10^`DECDPUN` units.

## Dependencies
It includes `decNumber.h`, `decPacked.h`, and `decNumberLocal.h`, plus `<string.h>` for `NULL`. It relies on `decNumberZero`, decimal power tables, and local arithmetic helpers such as `X10`.

## Integration Points
Callers can use this module to move between general `decNumber` values and packed decimal storage used by external systems. It complements, rather than overlaps with, the DPD-based `decimal32/64/128` modules.

## Risks
Error handling is asymmetric but intentional: invalid input returns `NULL` and leaves the caller with either unchanged outputs or a zeroed `decNumber`. Scale validation is subtle because negative scales imply large positive exponents and can overflow range checks. The packed format is also fragile around sign-nibble placement; any non-final sign nibble or non-decimal nibble is rejected.

## Test/Build Signals
The code has explicit failure paths for oversize coefficients, special values, bad sign nibbles, bad digit nibbles, and exponent overflow/underflow. There are no local debug hooks, so confidence comes from conversion round-trip testing rather than built-in tracing.
