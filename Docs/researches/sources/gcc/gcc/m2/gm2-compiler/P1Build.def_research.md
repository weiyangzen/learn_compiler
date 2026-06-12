# Research: sources/gcc/gcc/m2/gm2-compiler/P1Build.def

## Purpose
`P1Build` exposes the pass-1 parser entry point with error recovery. This pass advances beyond initial syntax acceptance into a later structured build phase.

## Important APIs/data structures
The interface exports only `CompilationUnit() : BOOLEAN`, keeping the pass boundary simple and driver-friendly.

## Control flow
The driver invokes `CompilationUnit` during pass 1 and uses the returned boolean to decide whether subsequent passes can rely on pass-1 results. The consistent shape with the other `P*Build` modules suggests a uniform pass harness.

## Dependencies
The definition imports nothing. Hidden dependencies include pass-1 grammar actions and the pass-1 symbol-building layer.

## Integration points
This module integrates with `M2Pass`, `P1SymBuild`, and the surrounding multi-pass pipeline. It is likely the parser front for definition/import/export and early symbol construction semantics.

## Risks
As with other pass-level parsers, a boolean result can mask partial recovery. Consumers need to respect the pass ordering and not treat pass-1 success as proof that later semantic work cannot still fail.

## Test/build signals
The consistent `CompilationUnit` contract across passes is the main signal. Validation should assert that pass 1 can recover from local syntax damage while still producing enough structure for later passes when appropriate.
