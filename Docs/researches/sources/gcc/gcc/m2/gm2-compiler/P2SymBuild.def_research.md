# Research: sources/gcc/gcc/m2/gm2-compiler/P2SymBuild.def

## Purpose
`P2SymBuild` defines the largest semantic-action surface in the listed files. Pass 2 constructs detailed symbols and types, formal parameters, constants, records, arrays, variants, procedures, and type information for constant expressions.

## Important APIs/data structures
The API falls into clear clusters. Scope framing is handled by `BlockStart`, `BlockEnd`, `BlockBegin`, `BlockFinally`, plus the various `P2StartBuild*Module` and `EndBuild*Module` routines. Import/export handling continues through `BuildImport*` and `BuildExport*`. Core value/type builders include `BuildNumber`, `BuildString`, `BuildConst`, `StartBuildEnumeration`, `BuildSubrange`, `BuildVariable`, `BuildType`, `BuildPointerType`, `BuildSetType`, `BuildRecord`, `BuildFieldRecord`, `StartBuildVarient`, `BuildVarientSelector`, `StartBuildArray`, `EndBuildArray`, `BuildProcedureType`, and `BuildFormalType`. Procedure-specific builders cover headings, return types, optargs, varargs, no-return attributes, and formal-parameter assembly. Finally, `Seen*`, `DetermineType`, `PushType`, `PopType`, and `RememberConstant` show a side channel for tracking the type/category of constant expressions.

## Control flow
This pass is driven by parser stack layouts documented in the comments. It starts/ends scopes, turns lexical literals into symbols, constructs declaration symbols from stacked names and types, refines procedures with parameter and return-type information, and maintains transient type-state while parsing constant expressions. Many procedures both consume parser stack state and mutate the symbol table, so ordering is essential.

## Dependencies
No explicit imports appear, but the interface clearly depends on parser stacks, symbol and type tables, import/export metadata, and later quad generation that will consume these symbols. `BlockFinally` and related APIs also tie it to exception/finalization structure.

## Integration points
`P2SymBuild` is central to semantic construction and therefore integrates with `P2Build`, the shared symbol universe, range/type checking, procedure-call checking, and later IR generation.

## Risks
This interface is wide and stack-sensitive. Incorrect stack contents, wrong phase ordering, or stale "seen type" state can misbuild declarations in ways later passes cannot easily recover from. Variant-record and procedure-signature logic are especially regression-prone because they mix complex nesting with semantic constraints.

## Test/build signals
The definition supplies detailed stack contracts and clear functional clusters, which makes targeted validation possible. Strong signals include correct construction of records/variants/arrays, procedure signatures with varargs or optargs, and stable type inference for constant expressions via the `Seen*` and `DetermineType` path.
