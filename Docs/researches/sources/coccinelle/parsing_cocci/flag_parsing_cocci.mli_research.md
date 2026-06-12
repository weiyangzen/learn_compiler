# Research: sources/coccinelle/parsing_cocci/flag_parsing_cocci.mli

## Purpose
This interface exposes the shared parser-configuration refs used across the `parsing_cocci` subsystem.

## Important APIs/Data Structures
- Exported refs: `sgrep_mode`, `show_SP`, `show_iso_failures`, `interpret_inverted`, `iso_limit`, `disabled_isos`, `keep_ml_script`, `id_utils_index`, `in_minus`, `debug_parse_cocci`, `generating_mode`.

## Control Flow
- The interface is purely declarative; consumers read and write refs directly.
- It encodes a global-configuration model rather than parameterized function calls.

## Dependencies
- No interface-level dependencies besides built-in OCaml types.

## Integration Points
- Driver code can set flags before parsing.
- Parser helpers, isomorphism passes, and debugging code can consult the same refs without import cycles through heavier modules.

## Risks
- The interface exposes mutable process-global state with no reset API, so callers must manage test isolation manually.
- Semantics of several flags are only documented in comments, not types.

## Test/Build Signals
- Signature changes break dependent modules immediately.
- Behavior must be validated indirectly by scenario tests that toggle the flags.
