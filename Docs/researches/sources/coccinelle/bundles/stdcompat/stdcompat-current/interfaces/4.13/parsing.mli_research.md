# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.13/parsing.mli

## Purpose
Surfaces parser-engine state inspection such as symbol positions, semantic values, and parser error signaling.

The signature declares 2 type definition(s), 2 exception(s), 0 nested module or module-type item(s), 14 value/external entry point(s), and 0 explicit runtime primitive binding(s).

## Important APIs/Data Structures
- `Parse_error` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `YYexit` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `symbol_start` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `symbol_end` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `rhs_start` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `rhs_end` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `symbol_start_pos` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `symbol_end_pos` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- Key exposed type forms include `type parser_env`, `type parse_tables`.

## Control Flow
Generated parsers populate global parser-engine state, and the exposed functions read positions, values, or trigger parser errors from that state.

## Dependencies
- Cross-module references to `Lexing`.
- Cross-module references to `Obj`.
- Stdlib runtime types and compiler-version compatibility wiring implied by the `stdcompat-current/interfaces/<version>` path.

## Integration Points
- This file is a version-pinned interface snapshot for OCaml `4.13` inside `stdcompat`, so downstream compatibility code can select the right standard-library surface for that compiler release.
- The module forms parser-toolchain glue: generated lexers/parsers or hand-written stream consumers depend on these exact types and exceptions to compose correctly.

## Risks
- Parser state APIs are only valid in parser-engine contexts, so misuse can expose meaningless positions or values.
- Error handling is exception-based and tightly coupled to generated parsers.

## Test/Build Signals
- The interface path itself is a build signal: `interfaces/4.13/parsing.mli` is a compiler-version snapshot that must stay synchronized with the OCaml `4.13` surface expected by `stdcompat`.
- Exception declarations are part of the observable ABI; tests should cover both normal and failure paths because callers may pattern-match on these constructors directly.
- The file is a pure signature surface with no inline implementation clues, so confidence must come from downstream type-checking and behavioral tests of modules that implement or wrap it.
- No inline tests, dune stanzas, or comments appear in this source file; verification has to come from builds and consumers that type-check against the declared signatures.
