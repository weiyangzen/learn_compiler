# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/inliner.mli

## Purpose
Publishes the IL inlining optimization as a single whole-program transformation.

## Important APIs/Data Structures
- `val inline : IL.program -> IL.program`.

## Control Flow
The interface suggests a pure transform from program to program, hiding the implementation’s internal reachability and inlining heuristics.

## Dependencies
Depends on the public `IL.program` type.

## Integration Points
Code-generation pipelines can insert this pass without needing to know about traversal details.

## Risks
Callers cannot tune heuristics or scope; any behavioral change inside the implementation affects all generated-code optimization consumers.

## Test/Build Signals
Build-time verification is signature conformance. Runtime validation is successful compilation and behavior of generated parser code.
