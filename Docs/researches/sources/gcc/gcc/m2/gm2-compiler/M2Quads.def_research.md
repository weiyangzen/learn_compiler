# Research: sources/gcc/gcc/m2/gm2-compiler/M2Quads.def

## Purpose
`M2Quads` is the front end's central intermediate-representation builder and inspector. It defines the quad operator space and exposes the procedures used to emit control flow, expressions, declarations, constructors, exceptions, scaffolding hooks, and debug metadata.

## Important APIs/data structures
The key exposed data structure is `QuadOperator`, a large enum covering arithmetic, control flow, calls, file/module markers, checks, exception support, initialization/finalization markers, and debug directives such as `LineNumberOp` and `StatementNoteOp`. The API surface splits into several families: option-state emitters (`SetOptionCoding`, `SetOptionProfiling`, `SetOptionOptimizing`), quad queries (`GetQuad*`, `Is*`, `CountQuads`, `DumpQuadruples`), low-level mutation (`PutQuad`, `SubQuad`, `EraseQuad`), file/scope framing (`StartBuildDefFile`, `StartBuildModFile`, `EndBuildFile`, `BuildModuleStart`, `BuildProcedureStart/End`), control-flow builders (`BuildIf*`, `BuildLoop`, `BuildFor*`, `BuildCase*`, `BuildReturn`), expression/designator builders, constructor support, range/overflow support, inline asm support, and analysis helpers like `LoopAnalysis` and `MustCheckOverflow`.

## Control flow
The module is used incrementally while parsing and semantic actions execute. Clients push declarations, expressions, and statement fragments into the current quad stream; later procedures backpatch, fold, inspect, or annotate that stream. The start/end file and procedure markers imply a scoped emission model, and the query procedures support later optimization, SSA, range checking, and code generation passes.

## Dependencies
The definition imports `SYSTEM.WORD` and `DynamicStrings.String`. The API shape shows hidden dependencies on token numbering, symbol numbering, constructor stacks, range-check machinery, statement-note/debug options, and scaffold/runtime generation.

## Integration points
`M2Quads` is the integration hub for parser actions (`P2*`/`P3*`), range checking, optimization, scope slicing, scaffold generation, diagnostics, and eventual GCC tree/gimple lowering. Many other modules refer to quads by numeric id, so this interface defines a major contract boundary.

## Risks
This is a very broad stateful API using raw `CARDINAL` handles for symbols, tokens, quads, and ranges. Correctness depends on strict call ordering, balanced start/end markers, and matching stack expectations documented in comments. Regressions here can corrupt multiple later phases at once.

## Test/build signals
The definition itself provides unusually strong signals: operator taxonomy, paired start/end builders, many `Is*` predicates, and explicit dump/display entry points. Useful validation includes quad dumps for representative modules, correct backpatching around branches and loops, and stable counts/queries after optimization.
