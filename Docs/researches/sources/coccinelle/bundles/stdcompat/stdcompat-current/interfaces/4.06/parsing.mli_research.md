# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.06/parsing.mli

## Purpose
This file is the OCaml 4.06 stdcompat signature snapshot for `Parsing`. Defines parser-runtime inspection hooks for ocamlyacc-style parsers, especially around current tokens and recovery. The file is interface-only, so its main role in this repository is to preserve the expected type/export contract rather than to expose implementation details.

## Important APIs/Data Structures
- Export surface: 2 type declarations, 14 values, 0 externals, 2 exceptions, and 0 module/module-type declarations.
- Key declared types: `parser_env` and `parse_tables`.
- Key callable entry points: `symbol_start`, `symbol_end`, `rhs_start`, `rhs_end`, `symbol_start_pos`, `symbol_end_pos`, `rhs_start_pos`, `rhs_end_pos`, `clear_parser`, and `set_trace`.
- Exceptions surfaced directly by the interface: `Parse_error` and `YYexit`.

## Control Flow
Generated parser code calls into this runtime layer to inspect parser state, report current symbols, and handle recovery/diagnostics around shift-reduce execution.

## Dependencies
- signature-visible module references: `Lexing` and `Obj`. as a stdcompat interface snapshot, downstream code depends on this exact export surface for OCaml-version compatibility.

## Integration Points
Integrates with ocamlyacc-style parser drivers and diagnostic/reporting code that needs parser-state visibility.

## Risks
These hooks expose parser internals, so consumers are tightly coupled to generator/runtime behavior and error-recovery edge cases.

## Test/Build Signals
- Interface compatibility is the primary build signal here: consumers and stdcompat implementations must type-check against this exact `Parsing` signature for the `4.06` directory.
- Surface metrics for regression spotting: 2 type declarations, 14 values, 0 externals, 2 exceptions, and 0 module/module-type declarations.
- Explicit compatibility cues in the file: no runtime externals exposed, no deprecation attributes in this snapshot, and no nested functor/module abstractions exposed.
