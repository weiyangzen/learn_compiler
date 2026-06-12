# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.13/lexing.mli

## Purpose
Provides lexer buffer state, source positions, refill hooks, and the runtime engine interface consumed by generated lexers.

The signature declares 3 type definition(s), 0 exception(s), 0 nested module or module-type item(s), 21 value/external entry point(s), and 0 explicit runtime primitive binding(s).

## Important APIs/Data Structures
- `from_channel` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `from_string` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `set_position` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `lexeme` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `new_line` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `engine` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `new_engine` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `dummy_pos` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- Key exposed type forms include `type position`, `type lexbuf`, `type lex_tables`.

## Control Flow
The lexer buffer tracks mutable cursor, buffer, and position state. Generated lexer engines read from this state machine and return action numbers or lexemes.

## Dependencies
- Channel IO types (`in_channel`/`out_channel`)
- `bytes` buffers for mutable binary/text payloads
- Stdlib runtime types and compiler-version compatibility wiring implied by the `stdcompat-current/interfaces/<version>` path.

## Integration Points
- This file is a version-pinned interface snapshot for OCaml `4.13` inside `stdcompat`, so downstream compatibility code can select the right standard-library surface for that compiler release.
- The module forms parser-toolchain glue: generated lexers/parsers or hand-written stream consumers depend on these exact types and exceptions to compose correctly.

## Risks
- Lexer engines depend on mutable cursor state, refill discipline, and accurate position updates.
- Generated lexers can misreport locations if `new_line` and `set_position` are used inconsistently.

## Test/Build Signals
- The interface path itself is a build signal: `interfaces/4.13/lexing.mli` is a compiler-version snapshot that must stay synchronized with the OCaml `4.13` surface expected by `stdcompat`.
- The file is a pure signature surface with no inline implementation clues, so confidence must come from downstream type-checking and behavioral tests of modules that implement or wrap it.
- No inline tests, dune stanzas, or comments appear in this source file; verification has to come from builds and consumers that type-check against the declared signatures.
