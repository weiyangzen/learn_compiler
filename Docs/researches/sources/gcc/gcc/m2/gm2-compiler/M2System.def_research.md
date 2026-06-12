# Research: sources/gcc/gcc/m2/gm2-compiler/M2System.def

## Purpose
`M2System` publishes builtin `SYSTEM` module types and pseudo-operations. It is the front end's registry for low-level pervasive entities like `WORD`, `BYTE`, `ADDRESS`, sized numeric families, and address/bit-manipulation intrinsics.

## Important APIs/data structures
The exported globals `System`, `Loc`, `Word`, `Byte`, `Address`, `CSizeT`, `CSSizeT`, `COffT`, `Adr`, `TSize`, `TBitSize`, `AddAdr`, `SubAdr`, `DifAdr`, `MakeAdr`, `Rotate`, `Shift`, `Cast`, and `Throw` are the core symbol handles. The API then provides classification and lookup helpers: `InitSystem`, `GetSystemTypeMinMax`, `IsPseudoSystemFunction`, `IsPseudoSystemProcedure`, `IsPseudoSystemFunctionConstExpression`, `IsSystemType`, the sized-type constructors (`IntegerN`, `CardinalN`, `WordN`, `SetN`, `RealN`, `ComplexN`), and size/classification predicates such as `IsGenericSystemType`, `IsSameSizePervasiveType`, and `IsSameSize`.

## Control flow
Initialization code first materializes the builtin symbols with `InitSystem`. Later passes classify symbols through the `Is*` predicates, retrieve sized variants by bit length, and use size-comparison helpers when checking casts, assignments, or intrinsic calls.

## Dependencies
The interface imports `gcctypes.location_t`, although the visible procedures in the definition mostly work with symbol ids and booleans. That hints at deeper implementation ties to GCC-facing type creation or diagnostics. More broadly, this module depends on builtin symbol/type registration.

## Integration points
`M2System` integrates with semantic type checking, constant-expression legality, builtin call lowering, and target-specific size rules such as configurable `COFF_T` widths.

## Risks
Because the module exports many globally visible symbol handles, initialization order is critical. Target-size policy and dialect policy also need to stay synchronized with these builtin definitions, especially for sized types and long-double-related behavior elsewhere.

## Test/build signals
The definition gives strong signals for testing: builtin symbol registration, sized-type lookup by bit length, classification predicates, and size-comparison helpers. Validation should cover both recognition of canonical `SYSTEM` entities and correctness of target-size-dependent lookups.
