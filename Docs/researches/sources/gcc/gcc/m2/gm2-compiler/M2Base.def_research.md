# Research: sources/gcc/gcc/m2/gm2-compiler/M2Base.def

## Purpose
This module is the public catalog of gm2 base types, base procedures, and type-compatibility logic. It anchors semantic rules such as assignment, parameter passing, expression mixing, runtime-procedure classification, and complex/scalar promotion.

## Important APIs/Data Structures
The important exported data is the long list of global `CARDINAL` symbol IDs representing predefined types, constants, helper procedures, and runtime exceptions such as `Integer`, `Boolean`, `Real`, `Complex`, `New`, `Dispose`, `Inc`, `Excl`, and the `Exception*` set. The API includes initialization (`InitBase`), base-range lookup (`GetBaseTypeMinMax`), classification queries (`IsBaseType`, `IsOrdinalType`, `IsOrd`, `IsTrunc`, `IsFloat`, `IsInt`, `IsPseudoBaseFunction`, `IsPseudoBaseProcedure`, `IsNeededAtRunTime`), compatibility checks and checked variants, and type-combination helpers like `MixTypes`, `NegateType`, `ComplexToScalar`, `ScalarToComplex`, and `GetCmplxReturnType`.

## Control Flow
The module must be initialized early so the exported symbol IDs become meaningful. Later semantic phases query these globals and procedures repeatedly while resolving expressions, assignments, comparisons, parameter passing, and builtin semantics.

## Dependencies
It imports `NameKey.Name` and `gcctypes.location_t`, implying both naming and source-location-aware initialization or diagnostics.

## Integration Points
This is a central semantic dependency for the parser, type checker, constant evaluator, and runtime binding logic. Its checked compatibility procedures are especially important because they combine rule evaluation with error reporting.

## Risks
The large mutable global surface means initialization order matters. Dialect-specific compatibility allowances, pseudo-vs-runtime procedure distinctions, and complex-number promotion rules are all subtle and easy to regress.

## Test/Build Signals
Good signals are correct initialization of predefined symbols, stable compatibility results for assignments and parameters, and correct runtime classification for base procedures. Build breakage here is high impact because many other frontend modules rely on these exported globals and signatures.
