# Research: sources/gcc/libdecnumber/dpd/decimal128.h

## Purpose
This header defines the raw decimal128 storage type, its format constants, local sign-manipulation helpers, and the public DPD conversion/string/canonicalization API.

## Important APIs/Data Structures
`decimal128` is a 16-byte struct of raw bytes. Important constants include `DECIMAL128_Pmax`, `DECIMAL128_Emax`, `DECIMAL128_Emin`, `DECIMAL128_Bias`, `DECIMAL128_EconL`, and special-value markers `DECIMAL_NaN`, `DECIMAL_sNaN`, and `DECIMAL_Inf`. Public APIs cover string conversion, `decNumber` conversion, canonical checks, and canonical rewriting.

## Control Flow
The file is declarative. It pulls in `decimal128Local.h` before the public prototypes so low-level sign helpers are always available with the type definition.

## Dependencies
It conditionally sets `DECNUMDIGITS`, includes `decNumber.h` if needed, then includes `decimal128Local.h` and `decimal128Symbols.h`. It also enforces a compile-time minimum `DECNUMDIGITS>=34` if the macro was already defined externally.

## Integration Points
`decimal128.c` implements the API. `decQuad.h` depends on this header indirectly through macro forwards for `decNumber` conversion, making decimal128 the storage/interchange substrate for quad precision.

## Risks
The raw-byte struct hides no invariants, so callers can easily construct noncanonical or malformed values unless they stay on the API surface. The compile-time `DECNUMDIGITS` constraint is also important: incorrect external sizing would make supposedly safe `decNumber` conversions unsafe.

## Test/Build Signals
The `#error` guard on insufficient `DECNUMDIGITS` is the strongest build-time safety signal. The inclusion of `decimal128Local.h` also signals that compiler/runtime helpers outside the main decNumber package rely on this exact storage type.
