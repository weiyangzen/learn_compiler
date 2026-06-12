# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.14/arg.mli

## Purpose
Defines command-line specification combinators and parsing entry points for programs that consume Unix-style argument vectors.

The signature declares 5 type definition(s), 2 exception(s), 0 nested module or module-type item(s), 14 value/external entry point(s), and 0 explicit runtime primitive binding(s).

## Important APIs/Data Structures
- `parse` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `parse_argv` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `usage` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `align` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `current` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `read_arg` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `Help` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `Bad` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- Key exposed type forms include `type spec`, `type key`, `type doc`, `type usage_msg`.

## Control Flow
Control flows from a specification table into parsing functions that iterate argv-like inputs, dispatch callbacks, and terminate through normal returns, usage output, or parsing exceptions.

## Dependencies
- Stdlib runtime types and compiler-version compatibility wiring implied by the `stdcompat-current/interfaces/<version>` path.

## Integration Points
- This file is a version-pinned interface snapshot for OCaml `4.14` inside `stdcompat`, so downstream compatibility code can select the right standard-library surface for that compiler release.

## Risks
- Argument specifications can raise parsing failures or exit early through usage handlers and callbacks.
- Callback-based setters make side effects part of parsing, so option order and repeated flags matter.

## Test/Build Signals
- The interface path itself is a build signal: `interfaces/4.14/arg.mli` is a compiler-version snapshot that must stay synchronized with the OCaml `4.14` surface expected by `stdcompat`.
- Exception declarations are part of the observable ABI; tests should cover both normal and failure paths because callers may pattern-match on these constructors directly.
- The file is a pure signature surface with no inline implementation clues, so confidence must come from downstream type-checking and behavioral tests of modules that implement or wrap it.
- No inline tests, dune stanzas, or comments appear in this source file; verification has to come from builds and consumers that type-check against the declared signatures.
