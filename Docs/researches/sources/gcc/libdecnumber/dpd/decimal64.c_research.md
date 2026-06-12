# Research: sources/gcc/libdecnumber/dpd/decimal64.c

## Purpose
This file implements DPD decimal64 conversion, formatting, canonicalization, and the shared DPD encode/decode helpers used by decimal32, decimal64, decimal128, and the decFloat wrappers.

## Important APIs/Data Structures
Public APIs include `decimal64FromNumber`, `decimal64ToNumber`, `decimal64ToString`, `decimal64ToEngString`, `decimal64IsCanonical`, and `decimal64Canonical`. This file also defines the shared low-level helpers `decDigitsToDPD` and `decDigitsFromDPD`, plus shared tables through `decDPD.h`. Internally it treats decimal64 payloads as two `uInt` words and uses `COMBEXP`, `COMBMSD`, `DPD2BIN`, `BIN2DPD`, and `BIN2CHAR`.

## Control Flow
The high-level conversion path mirrors decimal32/128: optionally pre-round under a decimal64 context, encode specials or finite values, clamp zeros and folded exponents, then serialize with endian handling. The reverse path decodes sign, combination field, exponent continuation, and enough declets to reconstruct the coefficient. `decDigitsToDPD` converts a `decNumber` coefficient into declet-packed words with optional left padding, while `decDigitsFromDPD` walks packed declets back into `decNumber` units.

## Dependencies
It includes `dconfig.h`, `decNumber.h`, `decNumberLocal.h`, `decimal64.h`, and `decDPD.h`, plus standard string and stdio headers. Other listed DPD modules declare extern dependencies on helpers and tables implemented here.

## Integration Points
This file is the central shared backend for the DPD family. `decimal32.c` and `decimal128.c` depend on its helper functions and lookup tables, while higher-level `decSingle` and `decQuad` conversion macros ultimately rely on those same helpers through decimal32/128.

## Risks
This is the highest-coupling file in the listed DPD subset. A bug in `decDigitsToDPD` or `decDigitsFromDPD` would affect all DPD widths and both fixed-width wrapper families. The helper code is also tuned around `DECDPUN`, table layout, and word packing, so configuration changes are risky.

## Test/Build Signals
The file exposes `DECTRACE`/`DECCHECK` debug hooks, explicit canonicality helpers, and shared-table generation through `decDPD.h`. Strong tests here are cross-width round trips, canonical/noncanonical payload discrimination, and helper-level coefficient encode/decode cases at declet boundaries.
