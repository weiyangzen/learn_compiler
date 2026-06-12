# Research: sources/coccinelle/parsing_cocci/flag_parsing_cocci.ml

## Purpose
`flag_parsing_cocci.ml` centralizes runtime flags that tune parser behavior, debug output, isomorphism handling, minus-context tracking, and special generation modes for SmPL parsing.

## Important APIs/Data Structures
- Boolean refs: `sgrep_mode`, `show_SP`, `show_iso_failures`, `interpret_inverted`, `keep_ml_script`, `in_minus`, `debug_parse_cocci`, `generating_mode`.
- Other refs: `iso_limit : int option ref`, `disabled_isos : string list ref`, `id_utils_index : string ref`.

## Control Flow
- There is no algorithmic control flow; the module exists as a shared configuration namespace.
- The flags are meant to be mutated by option parsing or surrounding driver code and read by parser helpers during execution.

## Dependencies
- No non-standard dependencies beyond OCaml refs.

## Integration Points
- Parsing and isomorphism-related code elsewhere can consult these refs to alter behavior without threading configuration explicitly.
- `in_minus` likely coordinates lexer/parser behavior when traversing minus sections.
- `generating_mode` signals a special parser use case for producing hardened semantic patches.

## Risks
- Global mutable flags create hidden coupling and make tests order-sensitive if they do not reset state.
- Some flags reflect legacy behavior, eg `sgrep_mode` is commented as no longer supported, which can confuse maintainers.

## Test/Build Signals
- No direct tests are embedded.
- Configuration regressions show up indirectly in integration tests that exercise command-line options, isomorphism reporting, or generation mode.
