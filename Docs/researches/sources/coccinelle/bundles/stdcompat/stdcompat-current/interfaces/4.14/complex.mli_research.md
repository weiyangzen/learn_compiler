# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.14/complex.mli

## Purpose
Defines the complex-number record type and arithmetic/transcendental operations over real and imaginary parts.

The signature declares 1 type definition(s), 0 exception(s), 0 nested module or module-type item(s), 18 value/external entry point(s), and 0 explicit runtime primitive binding(s).

## Important APIs/Data Structures
- `zero` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `one` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `i` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `neg` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `conj` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `add` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `sub` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `mul` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- Key exposed type forms include `type t`.

## Control Flow
Operations are pure numeric transforms over the `{ re; im }` record, often composing several floating-point primitives per call.

## Dependencies
- Stdlib runtime types and compiler-version compatibility wiring implied by the `stdcompat-current/interfaces/<version>` path.

## Integration Points
- This file is a version-pinned interface snapshot for OCaml `4.14` inside `stdcompat`, so downstream compatibility code can select the right standard-library surface for that compiler release.

## Risks
- Floating-point edge cases such as NaN, infinity, and cancellation propagate through the API.
- Approximate equality semantics must be chosen by callers, not by the interface.

## Test/Build Signals
- The interface path itself is a build signal: `interfaces/4.14/complex.mli` is a compiler-version snapshot that must stay synchronized with the OCaml `4.14` surface expected by `stdcompat`.
- The file is a pure signature surface with no inline implementation clues, so confidence must come from downstream type-checking and behavioral tests of modules that implement or wrap it.
- No inline tests, dune stanzas, or comments appear in this source file; verification has to come from builds and consumers that type-check against the declared signatures.
