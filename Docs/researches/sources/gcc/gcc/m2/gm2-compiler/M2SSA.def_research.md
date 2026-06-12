# Research: sources/gcc/gcc/m2/gm2-compiler/M2SSA.def

## Purpose
`M2SSA` exposes a very small SSA-related analysis hook for the front end. Its scope is intentionally modest: discover simple single-assignment opportunities rather than provide a full SSA framework.

## Important APIs/data structures
The interface exports `DiscoverSSA(scope)` and the compile-time constant `EnableSSA = FALSE`. There are no exposed data structures beyond numeric scope ids.

## Control flow
The intended flow is conditional analysis after quad construction for a given scope. Because `EnableSSA` is published as `FALSE`, the definition currently signals a feature gate or stubbed-off path rather than an always-on optimization stage.

## Dependencies
There are no imports, but `scope: CARDINAL` implies hidden dependence on the compiler's scope and quad numbering model. The comment about "single use write" suggests tight coupling to temporary-variable tracking in the IR.

## Integration points
This module would sit after IR generation and before optimization/code generation. It likely complements `M2Quads`, `M2Scope`, and optimization logic rather than replacing them.

## Risks
The public constant makes it easy for the feature to drift into an unused or under-tested state. If enabled later, the numeric scope-only interface gives little type safety around what regions are legal to analyze.

## Test/build signals
The clearest signal is the explicit feature flag. Validation would need both "feature disabled is harmless" and "discovery works for temporary single-write cases when enabled" paths.
