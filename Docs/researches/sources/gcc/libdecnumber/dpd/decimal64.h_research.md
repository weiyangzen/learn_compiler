# Research: sources/gcc/libdecnumber/dpd/decimal64.h

## Purpose
This header defines the raw decimal64 storage type and public DPD conversion/string/canonicalization API for 64-bit decimal values.

## Important APIs/Data Structures
`decimal64` is an 8-byte struct. Key constants include `DECIMAL64_Pmax`, `DECIMAL64_Emax`, `DECIMAL64_Emin`, `DECIMAL64_Bias`, `DECIMAL64_EconL`, and `DECIMAL64_Ehigh`, plus the standard special markers `DECIMAL_NaN`, `DECIMAL_sNaN`, and `DECIMAL_Inf`. The API surface mirrors the other DPD-width headers: string conversion, `decNumber` conversion, and canonical helpers.

## Control Flow
The file is declarative. It conditionally sets or validates `DECNUMDIGITS`, then provides the public prototypes and symbol-remap include.

## Dependencies
It includes `decNumber.h` when needed and always includes `decimal64Symbols.h`. A compile-time `#error` fires if externally supplied `DECNUMDIGITS` is smaller than 16.

## Integration Points
`decimal64.c` implements this interface and also hosts shared DPD helper routines used by the other DPD modules. This makes the header the API face for both direct decimal64 use and a central internal support file.

## Risks
The header’s apparent simplicity hides the fact that its implementation file is shared infrastructure for other modules. Interface changes here can therefore ripple more widely than the header alone suggests.

## Test/Build Signals
The `DECNUMDIGITS` guard is the major build-time signal. Published width and exponent constants give straightforward targets for conformance and boundary testing.
