# Research: sources/gcc/gcc/m2/gm2-libs-min/M2RTS.def

## Purpose
`M2RTS` exists to implement the smallest number of routines to enable GNU Modula-2 to link an executable (possibly targetting tiny embedded systems).

## Important APIs/data structures
- Type layer: `ArgCVEnvP`.
- Procedure/API entry points: `ConstructModules`, `DeconstructModules`, `RegisterModule`, `RequestDependant`, `ExecuteTerminationProcedures`, `ExecuteInitialProcedures`, `HALT`, `NoException`.

## Control flow
- The interface is organized in source order around `ConstructModules, DeconstructModules, RegisterModule, RequestDependant, ExecuteTerminationProcedures, ExecuteInitialProcedures, HALT, NoException`.
- Because this is a `.def` interface, the main flow signal comes from grouped declarations and the comments above them, not from executable statements.

## Dependencies
- Declared module dependencies: `SYSTEM (ADDRESS)`.
- Placement under `gm2-libs-min` shows the file is meant for tiny-link or bootstrap builds with deliberately narrow dependencies.

## Integration points
- `M2RTS` is intended to be imported by peer modules that need the contract declared here without depending on implementation details.
- Its integration edges are visible in the imported types and modules: `SYSTEM (ADDRESS)`.
- External code binds to the interface through `ConstructModules, DeconstructModules, RegisterModule, RequestDependant, ExecuteTerminationProcedures, ExecuteInitialProcedures, HALT, NoException` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- Opaque or underspecified types such as `ArgCVEnvP` make correct ownership and lifetime rules dependent on external documentation or the implementation body.

## Test/build signals
- The GNU runtime header shows the file ships as part of the GCC/GNU Modula-2 runtime, so successful library builds must keep this contract linkable across supported targets.
- Import lists provide an immediate smoke-test hint: if dependent modules such as the imported channel, runtime, or system units fail to build, this interface cannot be compiled or exercised meaningfully.
- A basic regression harness would at minimum compile a client that imports `M2RTS` and touches representative entry points such as `ConstructModules, DeconstructModules, RegisterModule, RequestDependant, ExecuteTerminationProcedures, ...`.
- The presence of low-level attributes, signal hooks, or raw addresses suggests cross-target build and runtime smoke tests are more valuable than pure syntax checks.
