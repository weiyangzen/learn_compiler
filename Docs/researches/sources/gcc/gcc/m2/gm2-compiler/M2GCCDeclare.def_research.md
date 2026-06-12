# Research: sources/gcc/gcc/m2/gm2-compiler/M2GCCDeclare.def

## Purpose
This module manages declaration of Modula-2 entities into GCC form, including deferred type/constant resolution and filtered dumps of watched symbols.

## Important APIs/Data Structures
The key exported callback types are `WalkAction = PROCEDURE (WORD)` and `IsAction = PROCEDURE (WORD) : BOOLEAN`. The API covers constant folding (`FoldConstants`), scope lifecycle (`StartDeclareScope`, `EndDeclareScope`), declaration entry points for parameters/constants/constructors/types/locals/procedures/modules, nested-procedure classification (`IsProcedureGccNested`), debug poisoning (`PoisonSymbols`), string promotion helpers, resolution bookkeeping (`CompletelyResolved`, `ConstantKnownAndUsed`, `PutToBeSolvedByQuads`), export marking, type min/max lookup, printing/dump support, and global initialization (`InitDeclarations`).

## Control Flow
A caller enters a scope, attempts to declare entities as soon as they are resolvable, and defers incomplete ones through the "try" APIs or "to be solved by quads" bookkeeping. After constants are folded and types become complete, the module can finalize declarations and optionally emit filtered dumps for watched symbols.

## Dependencies
It depends on `SYSTEM.WORD`, GCC `tree`, and `M2BasicBlock.BasicBlock`.

## Integration Points
This module is the main interface between frontend symbol/type state and GCC declarations. It ties directly into `M2ALU` through callback types, into control-flow blocks through `FoldConstants`, and into diagnostic/debug dump tooling through the watch-list APIs.

## Risks
Deferred declaration is the main risk area: partially known record, array, procedure, and constructor types can easily lead to premature or missing declarations. The watched-symbol dump path adds another stateful side channel that must stay aligned with declaration completion.

## Test/Build Signals
Useful signals are successful declaration of nested procedures, eventual resolution of deferred types/constants, and accurate filtered dumps for watched symbols. GCC API drift or declaration-order regressions would be high-impact failures.
