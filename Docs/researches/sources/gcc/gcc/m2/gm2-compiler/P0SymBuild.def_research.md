# Research: sources/gcc/gcc/m2/gm2-compiler/P0SymBuild.def

## Purpose
`P0SymBuild` defines the pass-0 symbol-building interface. This phase is responsible for early module/procedure registration and import tracking before later semantic passes refine the symbol graph.

## Important APIs/data structures
The API includes module/procedure registration (`RegisterProgramModule`, `RegisterImplementationModule`, `RegisterDefinitionModule`, `RegisterInnerModule`, `RegisterProcedure`), import handling (`RegisterImports`, `RegisterInnerImports`), scope/lifecycle control (`EndModule`, `EndProcedure`, `EndForward`, `EnterBlock`, `LeaveBlock`), and pass initialization (`P0Init`, `P1Init`). `EnterBlock` uses `NameKey.Name`.

## Control flow
The pass appears to begin with `P0Init`, then register top-level modules and imports as syntax is recognized, open and close nested blocks, register procedures, and finish modules with `EndModule`, at which point imported modules gain definition symbols. `P1Init` suggests deliberate handoff preparation for the next pass.

## Dependencies
The explicit dependency is `NameKey.Name`. The broader interface clearly depends on parser stack state, symbol tables, and module-universe bookkeeping.

## Integration points
This module is tightly coupled to the pass-0 parser and to later symbol passes that assume the initial module/procedure skeleton already exists. Its import registration also feeds definition-module resolution.

## Risks
Early-pass registration bugs are structural: once a module, procedure, or block is misregistered here, later passes inherit a distorted symbol graph. The sparse comments on a few procedures mean callers must already know the required stack discipline.

## Test/build signals
The pass boundary is explicit in the API, which is a useful signal. Validation should cover module kind registration, nested block entry/exit, forward-procedure termination, and correct handoff into pass 1.
