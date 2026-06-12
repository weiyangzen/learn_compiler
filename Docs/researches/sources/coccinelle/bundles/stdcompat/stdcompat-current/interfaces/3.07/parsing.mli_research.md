# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/3.07/parsing.mli
## Purpose
Parser-runtime signature exposing semantic-position queries, parser tables, and parse-loop integration points for generated parsers.

## Important APIs/Data Structures
notable functions: `symbol_start`, `symbol_end`, `rhs_start`, `rhs_end`, `symbol_start_pos`, `symbol_end_pos`, `rhs_start_pos`, `rhs_end_pos`, `clear_parser`, `yyparse`, `peek_val`, `is_current_lookahead` named types: `parser_env`, `parse_tables` exceptions: `Parse_error`, `YYexit`

## Control Flow
Generated parsers call into these entry points as reductions and shifts occur, using `symbol_*`/`rhs_*` accessors and `yyparse` with a `parse_tables` record plus lexer callback. Because this is an `.mli` file, implementation details are intentionally absent; the control-flow discussion here is limited to the sequencing implied by the exported interface.

## Dependencies
This signature depends on `Obj.t`, `Lexing.position`, `parse_tables`.

## Integration Points
This file sits under the versioned `interfaces/3.07` snapshot tree, so its direct role is to preserve the public surface of `parsing` for that compiler release. Within the listed bundle, the large `dune-rules.inc` generator table shows that corresponding `stdcompat__...` module interfaces and implementations are emitted from templates, so this snapshot is an obvious upstream contract for compatibility generation, review, and drift detection. Any consumer that wants a uniform API across compiler versions has to reconcile this exact signature with neighboring version snapshots.

## Risks
This interface couples tightly to parser-generator output; any mismatch in `parse_tables` shape or exception handling breaks generated parsers immediately. The report is based strictly on the signature snapshot, so hidden implementation costs or invariants may exist behind abstract types.

## Test/Build Signals
Signature-only file: it does not implement behavior directly, so build confidence comes from type-checking downstream code against it rather than from local execution. This is the earliest listed snapshot for the module in this work item, so later versions are the main drift reference. No later drift is visible inside the listed version slice for this module.
