# Research: sources/gcc/libdecnumber/dpd/decimal32.h

## Purpose
This header defines the raw decimal32 storage type and the public DPD conversion/string/canonicalization API for 32-bit decimal values.

## Important APIs/Data Structures
`decimal32` is a 4-byte struct. Important constants include `DECIMAL32_Pmax`, `DECIMAL32_Emax`, `DECIMAL32_Emin`, `DECIMAL32_Bias`, `DECIMAL32_EconL`, `DECIMAL32_Ehigh`, and the special markers `DECIMAL_NaN`, `DECIMAL_sNaN`, and `DECIMAL_Inf`. The API surface includes `decimal32FromString`, `decimal32ToString`, `decimal32ToEngString`, `decimal32FromNumber`, `decimal32ToNumber`, `decimal32IsCanonical`, and `decimal32Canonical`.

## Control Flow
The header is declarative. It also conditionally chooses a default `DECNUMDIGITS` and checks pre-existing values for sufficient precision support.

## Dependencies
It conditionally includes `decNumber.h` and always includes `decimal32Symbols.h`. The compile-time guard requires `DECNUMDIGITS>=7` if that macro is supplied externally.

## Integration Points
This is the DPD backend that `decSingle` uses for `decNumber` bridging. `decimal32.c` implements all declared behavior.

## Risks
As with the other raw storage structs, callers can create malformed bytes unless they stay on the API surface. The compile-time digit guard is necessary because insufficient `decNumber` storage would break supposedly safe conversions.

## Test/Build Signals
The `#error` check on `DECNUMDIGITS` is the primary build-time safety signal. The published constants provide clear conformance targets for encoding and formatting tests.
