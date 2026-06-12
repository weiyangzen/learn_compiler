# Research: sources/gcc/gcc/m2/gm2-compiler/P3SymBuild.def

## Purpose
`P3SymBuild` defines pass-3 symbol-building and semantic-finalization actions. Compared with pass 2, it focuses on validation and late-binding tasks such as import legality, subrange construction, address binding, and optional-argument initialization.

## Important APIs/data structures
Major groups are module/procedure lifecycle (`P3StartBuild*Module`, `P3EndBuild*Module`, `StartBuildInnerModule`, `EndBuildInnerModule`, `StartBuildProcedure`, `EndBuildProcedure`, `EndBuildForward`), import validation (`CheckCanBeImported`, `CheckImportListOuterModule`), procedure-heading handling (`BuildProcedureHeading`), type/value completion (`BuildSubrange`, `BuildConst`, `BuildNulName`), and late symbol mutation (`BuildVarAtAddress`, `BuildOptArgInitializer`).

## Control flow
Like earlier symbol-builder passes, pass 3 is parser-stack-driven. It re-enters module and procedure scopes, validates imports against already-built definition-module exports, finalizes constants and subranges, attaches fixed addresses to variables, and records default values for optional parameters. The presence of token-number arguments on module end routines suggests more precise late diagnostics than earlier passes.

## Dependencies
There are no explicit imports, but the interface depends on prior-pass symbol tables, import/export metadata, parser stack layout, and diagnostics tied to token positions.

## Integration points
`P3SymBuild` is the semantic bridge between earlier symbol construction and final code/IR generation. Import legality checks and address/default-value assignment are especially important integration points for later correctness.

## Risks
This pass relies on the completeness of earlier passes. If imports, exports, or symbols were misbuilt earlier, pass 3 will surface secondary errors or attach late properties to the wrong symbols. The stack-discipline comments again indicate a fragile call contract.

## Test/build signals
The interface gives good targets for validation: legal vs illegal imports, proper subrange completion, fixed-address variable declarations, and optional-parameter default initialization. Correct token-based end-of-module checking is another visible signal.
