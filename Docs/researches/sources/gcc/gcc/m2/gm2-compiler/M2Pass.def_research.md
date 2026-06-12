# Research: sources/gcc/gcc/m2/gm2-compiler/M2Pass.def

## Purpose
`M2Pass` centralizes the notion of "current compiler pass." It gives the rest of the front end a simple state machine for selecting and querying the active phase.

## Important APIs/data structures
There is no exposed type; the public interface is a set of mutators and predicates. State transitions are written through `SetPassToNoPass`, `SetPassToPass0`, `SetPassToPass1`, `SetPassToPass2`, `SetPassToPassC`, `SetPassToPass3`, `SetPassToPassHidden`, `SetPassToCodeGeneration`, and `SetPassToErrorPass`, and queried through the matching `Is*` predicates.

## Control flow
The module implies a single active pass at a time. A driver or parser wrapper sets the pass before invoking a syntax or symbol-building stage, and downstream modules guard behavior by asking `IsPass*`. The presence of hidden-type, code-generation, and error-pass states shows that the pass system is used for more than the numbered parser phases.

## Dependencies
The definition imports nothing, which is consistent with it being a pure global-state utility. Its practical dependencies are the multi-pass parser/symbol-builder architecture that consumes this state.

## Integration points
Every pass-oriented module can branch on `M2Pass`, especially the `P0*`, `P1*`, `P2*`, `P3*`, and code-generation paths. It is also a likely integration point for diagnostics that need to vary severity or expectations by pass.

## Risks
Because the interface is entirely imperative, misordered state changes can leak pass context across phases. There is also no typed enum boundary in the public API, so illegal transitions are prevented only by convention.

## Test/build signals
The interface cleanly enumerates all supported phases, which makes pass-transition testing straightforward. A reliable build signal is that each parser/symbol-builder stage can assert the expected `IsPass*` predicate while running.
