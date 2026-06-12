# Research: sources/gcc/gcc/m2/gm2-compiler/M2Bitset.def

## Purpose
This module publishes the predefined `BITSET` type and its element-number type to the rest of the frontend.

## Important APIs/Data Structures
The exported state is two global symbol IDs, `Bitset` and `Bitnum`. The API consists of `MakeBitset`, which creates and declares the type, and `GetBitsetMinMax`, which returns the allowed bounds for `BITSET`.

## Control Flow
Initialization code is expected to call `MakeBitset` before semantic checks rely on `Bitset` or `Bitnum`. Later consumers can query bounds when evaluating set operations or checking range legality.

## Dependencies
This definition module has no explicit imports, reinforcing that it is mostly a public declaration surface over hidden implementation state.

## Integration Points
It integrates with base-type initialization, set semantics, and any code that needs to map Modula-2 `BITSET` onto GCC-compatible ranges or storage.

## Risks
Because the module exposes globals without encapsulation, callers must respect initialization order. Any mismatch between declared bounds here and set-manipulation logic elsewhere would cause subtle semantic errors.

## Test/Build Signals
Useful signals are correct publication of the two symbol IDs and sensible min/max values that agree with set-expression code. Build regressions would show up quickly as unresolved globals or missing initialization calls.
