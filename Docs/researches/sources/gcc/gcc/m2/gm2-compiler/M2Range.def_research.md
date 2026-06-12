# Research: sources/gcc/gcc/m2/gm2-compiler/M2Range.def

## Purpose
`M2Range` records and later realizes runtime and compile-time range/type checks. It exists because some bounds and type relationships are only fully known after front-end declaration work and later optimization.

## Important APIs/data structures
The interface is built around `Init*Check` and `Init*RangeCheck` constructors that return `CARDINAL` handles for deferred checks: assignment, return, subrange, array subscript, pointer-nil, loop bounds, divide/modulus safety, set membership, shifts/rotates, parameter compatibility, expression typing, and case bounds. Realization and folding are handled by `CodeRangeCheck`, `FoldRangeCheck`, and `CodeErrorCheck`. Helper APIs such as `OverlapsRange`, `IsEqual`, `IsGreater*`, `GetMinMax`, and `BuildIfCall*HandlerLoc` connect the check model to GCC trees and source locations.

## Control flow
Front-end semantic actions create check descriptors while building quads or symbols. Later, after declaration resolution and optimization have exposed concrete subrange limits, the compiler folds trivial checks away or emits runtime handlers through `CodeRangeCheck` and `CodeErrorCheck`. This two-phase design is explicitly documented in the file comments.

## Dependencies
The module imports `CDataTypes.ConstCharStar`, `gcctypes.location_t`, `gcctypes.tree`, and `DynamicStrings.String`. That makes it a bridge between Modula-2 semantic information and GCC tree-building/runtime-call generation.

## Integration points
It integrates closely with `M2Quads`, declaration/type resolution, loop lowering, expression checking, and the runtime exception/handler layer. The pointer and no-return/no-else checks also tie it to diagnostics and language semantics.

## Risks
Deferred checking is powerful but timing-sensitive. If callers create a range record with the wrong token or symbol ids, later code generation will emit misleading diagnostics or incorrect handler calls. The wide variety of check kinds also increases the risk of partial coverage.

## Test/build signals
The strongest signal is the explicit separation between initialization, folding, and code emission. Good validation includes compile-time folding of obvious in-range cases, runtime calls for remaining checks, and correct location-aware handlers for divide-by-zero, missing `RETURN`, and missing `CASE ELSE`.
