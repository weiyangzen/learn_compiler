# Research: sources/gcc/gcc/m2/gm2-compiler/M2ALU.def

## Purpose
This module is the compile-time value engine for gm2. It models Modula-2 values on top of GCC `tree` nodes and exposes the stack, coercion, arithmetic, set, constructor, and constant-evaluation operations needed by semantic analysis and declaration/codegen passes.

## Important APIs/Data Structures
`PtrToValue` is the opaque value container. The API exposes stack state predicates (`IsValueType...`), stack movement (`Push...`, `Pop...`, `PushFrom`, `PopInto`), primitive literal loading, type coercions (`ConvertToInt`, `ConvertToType`, `CoerseLongRealToCard`), constant solving (`EvaluateValue`, `TryEvaluateValue`, `IsSolved`), arithmetic and comparison operators, rich set operations, constructor/array/record builders, dependency walkers (`IsConstructorDependants`, `WalkConstructorDependants`), and GCC-tree helpers such as `ConstructSetConstant`, `BuildRange`, and `PushTypeOfTree`.

## Control Flow
Callers build values incrementally on an internal stack, apply coercions and operations, and then either inspect solvedness or extract GCC trees. Some flows are immediate expression evaluation; others defer through symbol-based solving and constructor dependency walking. Constructor-oriented procedures show a second control path where aggregate constants are opened, populated, and later transformed into typed GCC trees.

## Dependencies
It depends on `NameKey.Name`, callback types from `M2GCCDeclare`, and GCC tree nodes from `gcctypes.tree`.

## Integration Points
This module is central to constant folding, semantic evaluation of symbols, aggregate constructor handling, and the handoff from frontend value semantics into GCC trees. The callback integration with `M2GCCDeclare` shows it participates directly in declaration-resolution workflows.

## Risks
The interface is broad and stateful, which means hidden global stack discipline is critical. Token numbers are threaded through many operations for diagnostics, so stale or synthetic tokens can degrade error quality. Coercion rules, overflow tracking, and constructor dependency resolution are all plausible regression hotspots.

## Test/Build Signals
Strong signals include stable folding of integer/real/complex/set expressions, correct constructor resolution, correct overflow reset behavior, and consistent tree extraction after mixed-type operations. Signature-level build breakage is also likely because many passes depend on this module's large exported surface.
