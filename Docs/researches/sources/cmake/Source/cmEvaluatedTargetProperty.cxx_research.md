# Research: sources/cmake/Source/cmEvaluatedTargetProperty.cxx

## Purpose
Implements evaluation of target property entries after generator expressions are resolved and list-valued results are expanded. It also gathers interface-property contributions from linked targets and file sets.

## Important APIs/Data Structures
- `EvaluatedTargetPropertyEntry` stores `cmLinkItem`, backtrace, expanded `Values`, and `ContextDependent`.
- `EvaluateTargetPropertyEntry` and `EvaluateTargetPropertyEntries`.
- `AddInterfaceEntries` and `AddInterfaceFileSetsEntries`.
- Internal helpers `addInterfaceEntry` and `addInterfaceFileSetsEntry`.

## Control Flow
For direct entries, `EvaluateTargetPropertyEntry` evaluates the generator expression in the provided context, expands the resulting list, and remembers whether a context-sensitive condition occurred. For interface aggregation, helper functions walk linked libraries, construct `cm::GenEx::Evaluation` contexts that mimic evaluation from the consumer target, and append the resolved interface property values from each dependency.

## Dependencies
Depends on generator-expression context/evaluation types, generator targets and file sets, `cmLinkItem`, `cmTargetPropertyEntry`, and list expansion helpers.

## Integration Points
This file sits in the target-property propagation pipeline. It is especially important for transitive compile/link metadata and for avoiding cycles involving runtime-interface targets through the `IncludeRuntimeInterface` switch.

## Risks
Transitive property evaluation is subtle and can create dependency cycles or context-sensitive results. The runtime-interface bypass exists specifically to avoid a cycle in implicit runtime target computation, so changes here can affect deep generator correctness.

## Test/Build Signals
Good tests cover list expansion, backtrace preservation, context-sensitive conditions, interface propagation through linked libraries, and the `IncludeRuntimeInterface::No` cycle-breaking path.
