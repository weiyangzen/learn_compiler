# Research: sources/gcc/gcc/algol68/a68-parser-scope.cc

## Purpose

`a68-parser-scope.cc` implements the Algol 68 frontend's static scope checker. It computes lifetime/scope summaries for routines and format texts, binds those summaries to tags, detects attempts to store transient names, warns about potential scope violations and uninitialized uses, and annotates nodes with non-local environment information used by later phases.

## Important APIs and Data Structures

The phase entry point is `a68_scope_checker(NODE_T *p)`.

Two local helper structures drive the analysis:

- `TUPLE_T`: `(level, transient)` summary describing where a value/name can safely live,
- `SCOPE_T`: linked-list node combining a `NODE_T *where` with a `TUPLE_T`.

Key helper families are:

- environment discovery: `gather_scopes_for_youngest`, `get_youngest_environs`, `get_non_local_environs`,
- rule checking: `scope_check`, `scope_check_multiple`, `check_identifier_usage`,
- declaration binding: `bind_scope_to_tag`, `bind_scope_to_tags`,
- statement walkers: `scope_statement`, `scope_serial_clause`, `scope_enclosed_clause`, `scope_formula`, `scope_routine_text`,
- construct-specific walkers for declarations, arguments, loops, cases, access clauses, and format text.

The file relies on parse-node and tag annotations such as `LEX_LEVEL`, `TAG_LEX_LEVEL`, `SCOPE`, `SCOPE_ASSIGNED`, `NON_LOCAL`, `YOUNGEST_ENVIRON`, and `STATUS` flags.

## Control Flow

`a68_scope_checker` runs in four major stages:

1. `get_youngest_environs` computes the youngest lexical environment captured by each `ROUTINE_TEXT` and `FORMAT_TEXT`.
2. `get_non_local_environs` marks nodes that reference a non-local but empty-environment chain, mainly for `LOC` generator handling.
3. `bind_scope_to_tags` assigns the computed scope of proc/format identities to their defining tags.
4. The actual static checks run over either a particular program or a prelude packet.

`scope_statement` is the central semantic dispatcher. It understands plain identifiers, coercion nodes inserted by the previous phase, calls, slices, selections, generators, formulas, assignations, routines, assertions, relations, format texts, and enclosed clauses.

The analysis works by gathering `SCOPE_T` summaries from subexpressions, then checking them against the destination lexical level using `scope_check` or `scope_check_multiple`.

Important examples:

- assigning or storing transient names is rejected,
- dereferenced/procedured/coerced values may be treated differently from ordinary units,
- `ROWING` and `UNITING` coercions can create or propagate transient scope requirements,
- calls check the callee for non-transient availability and arguments for transient-storage risks,
- slices and selections can make results transient when they expose flexible or ref-to-flex data.

Serial and clause walkers decide whether a subunit is terminal and therefore contributes to outward scope, mirroring the mode-checker's clause structure.

## Dependencies

This file depends on:

- the fully annotated parse tree from earlier phases, especially coercion nodes and `MOID`/`TAX` assignments,
- `a68.h` for scope-related fields, tree navigation, and diagnostics,
- `a68-pretty-print.h` for formatted diagnostic tokens,
- option handling from `options.h` for warning control such as `OPT_Wscope` and `OPT_Wuninitialized`.

It also relies on lexical-level metadata already attached during earlier parser construction.

## Integration Points

This is the concluding parser phase according to the file header. It integrates tightly with both prior and later passes:

- it depends on the coercion inserter because coercion kinds are analyzed explicitly in `is_coercion` and `scope_coercion`,
- it uses routine/format scope metadata later associated with tags for proper lifetime reasoning across identifiers,
- generator handling uses `NON_LOCAL` table information that can influence later storage/lowering choices,
- diagnostics produced here are semantic warnings rather than syntax or mode errors, so they complement the earlier passes instead of replacing them.

Prelude packets and ordinary programs both flow through the same analysis framework, with packet-specific entry routing.

## Risks

- The analysis is deliberately static and conservative. It warns for potential violations rather than proving concrete runtime misuse, so false positives are possible.
- Correctness depends on earlier coercion insertion. Missing or malformed coercion nodes can materially change scope results.
- Transience propagation through rows, unions, selections, and flexible references is subtle. Small changes to `scope_coercion` or `scope_statement` can shift many warnings.
- `check_identifier_usage` only warns for non-procedure identifiers tied to a defining tag. Uninitialized-use coverage is therefore intentionally partial.
- `get_non_local_environs` uses the shape of symbol-table chains and an `empty_table` heuristic. Changes in table construction could affect generator scope without any local edits here.

## Test/Build Signals

Useful signals are:

- warnings for stored transient names and potential scope escapes should appear on programs that return or assign names from inner scopes,
- proc and format identities should acquire stable `SCOPE` values via `bind_scope_to_tags`,
- code using slices, selections, rowing, uniting, and `LOC` generators should exercise the most specialized logic,
- the pass should accept both normal packets and prelude packets, confirming the packet-routing logic is sound.
