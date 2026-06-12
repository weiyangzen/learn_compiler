# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.13/callback.mli

## Purpose
Declares runtime hooks for registering and invoking OCaml values from foreign or callback-driven code.

The signature declares 0 type definition(s), 0 exception(s), 0 nested module or module-type item(s), 2 value/external entry point(s), and 0 explicit runtime primitive binding(s).

## Important APIs/Data Structures
- `register` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `register_exception` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.

## Control Flow
Registration functions populate runtime lookup tables, and later entry points resolve names or closures so foreign code can re-enter OCaml execution.

## Dependencies
- Stdlib runtime types and compiler-version compatibility wiring implied by the `stdcompat-current/interfaces/<version>` path.

## Integration Points
- This file is a version-pinned interface snapshot for OCaml `4.13` inside `stdcompat`, so downstream compatibility code can select the right standard-library surface for that compiler release.

## Risks
- Foreign callbacks depend on correct runtime registration and name matching.
- Type mismatches at callback boundaries are only weakly checked by the interface itself.

## Test/Build Signals
- The interface path itself is a build signal: `interfaces/4.13/callback.mli` is a compiler-version snapshot that must stay synchronized with the OCaml `4.13` surface expected by `stdcompat`.
- Exception declarations are part of the observable ABI; tests should cover both normal and failure paths because callers may pattern-match on these constructors directly.
- The file is a pure signature surface with no inline implementation clues, so confidence must come from downstream type-checking and behavioral tests of modules that implement or wrap it.
- No inline tests, dune stanzas, or comments appear in this source file; verification has to come from builds and consumers that type-check against the declared signatures.
