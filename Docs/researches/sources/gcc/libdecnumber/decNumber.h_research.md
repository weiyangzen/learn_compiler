# Research: sources/gcc/libdecnumber/decNumber.h

## Purpose
This header defines the public arbitrary-precision decimal number type for `libdecnumber` and exposes the core conversion, arithmetic, classification, and utility entry points. It is the root API that fixed-width decimal formats convert to and from.

## Important APIs/Data Structures
`decNumber` stores `digits`, `exponent`, `bits`, and an `lsu` array of base-10^`DECDPUN` units. Flag bits include `DECNEG`, `DECINF`, `DECNAN`, `DECSNAN`, and the aggregate `DECSPECIAL`. Key APIs cover string/integer/BCD conversion, arithmetic such as `decNumberAdd`, `decNumberMultiply`, `decNumberDivide`, transcendental helpers like `decNumberExp`, `decNumberLn`, `decNumberLog10`, and utilities such as `decNumberClass`, `decNumberTrim`, and `decNumberVersion`.

## Control Flow
The file itself is declarative. Callers create or receive a `decNumber`, then route through conversion functions or arithmetic operators that accept a `decContext *` for rounding and status propagation. The macro classifiers provide fast inline checks for finite, special, zero, and sign state before invoking heavier routines.

## Dependencies
The header requires `decContext.h` unless `DECCONTEXT` is already defined, and it includes `decNumberSymbols.h` for optional symbol remapping when building inside libgcc. Layout depends on compile-time `DECDPUN` and `DECNUMDIGITS`.

## Integration Points
Other listed modules use this type as their interchange format: packed decimal conversion, `decimal32/64/128`, and the `decSingle`/`decQuad` wrappers. The `decNumberToNumber`/`FromNumber` macros in fixed-width headers rely on this contract remaining stable.

## Risks
The structure size is compile-time sensitive: changing `DECDPUN` or `DECNUMDIGITS` without recompiling dependents would break ABI and data interpretation. The `lsu` trailing-storage convention is also easy to misuse because values with more than `DECDPUN` digits may require extra storage beyond the struct’s declared array.

## Test/Build Signals
This header contains compile-time sizing guards through `DECNUMUNITS` and documents the storage contract in comments rather than code assertions. Build behavior also changes under `IN_LIBGCC2` via the included symbol remap header.
