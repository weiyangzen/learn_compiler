# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.13/stack.mli

## Purpose
Defines a mutable LIFO stack with push/pop, inspection, traversal, and sequence conversion APIs.

The signature declares 1 type definition(s), 1 exception(s), 0 nested module or module-type item(s), 15 value/external entry point(s), and 0 explicit runtime primitive binding(s).

## Important APIs/Data Structures
- `create` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `push` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `pop` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `top` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `clear` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `copy` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `to_seq` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `Empty` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- Key exposed type forms include `type !'a t`.

## Control Flow
Operations mutate or inspect a LIFO structure in place, and iteration/fold traverse the current stack order without exposing its concrete representation.

## Dependencies
- Cross-module references to `Seq`.
- Stdlib runtime types and compiler-version compatibility wiring implied by the `stdcompat-current/interfaces/<version>` path.

## Integration Points
- This file is a version-pinned interface snapshot for OCaml `4.13` inside `stdcompat`, so downstream compatibility code can select the right standard-library surface for that compiler release.
- Sequence conversion functions provide a bridge to lazy pipelines, allowing callers to move between container APIs and `Seq.t`-based processing.

## Risks
- Stacks are mutable and partial operations such as pop/top can raise on emptiness.
- Shared mutable stacks make control flow implicit and harder to reason about.

## Test/Build Signals
- The interface path itself is a build signal: `interfaces/4.13/stack.mli` is a compiler-version snapshot that must stay synchronized with the OCaml `4.13` surface expected by `stdcompat`.
- Exception declarations are part of the observable ABI; tests should cover both normal and failure paths because callers may pattern-match on these constructors directly.
- Sequence conversion functions are a useful regression signal: they exercise traversal order and allocation boundaries without requiring knowledge of hidden representations.
- The file is a pure signature surface with no inline implementation clues, so confidence must come from downstream type-checking and behavioral tests of modules that implement or wrap it.
- No inline tests, dune stanzas, or comments appear in this source file; verification has to come from builds and consumers that type-check against the declared signatures.
