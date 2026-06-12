# Research: sources/coccinelle/parsing_cocci/free_vars.mli

## Purpose
This interface exposes the free-variable analysis contract for parsed SmPL rules and a reusable visitor for reference collection.

## Important APIs/Data Structures
- `collect_all_refs : Ast_cocci.meta_name list Visitor_ast.combiner` is the public low-level collector.
- `free_vars` returns six coordinated results:
  metavariable declarations,
  rewritten `Ast_cocci.rule` values,
  per-minirule free-variable lists,
  per-minirule negated-position summaries,
  grouped used-after/fresh-used-after/fresh-seed-used-after lists,
  and per-minirule position-variable lists.

## Control Flow
- The interface reflects a whole-pipeline analysis rather than a local query.
- The return type shows that the pass both rewrites rules and emits side-channel analysis products consumed elsewhere.

## Dependencies
- Depends on `Ast_cocci` and `Visitor_ast` at the interface level.
- The large tuple return type exposes direct coupling to downstream binding and position analyses.

## Integration Points
- Callers preparing rules for matching or CTL generation can run `free_vars` once and consume both the rewritten rules and the auxiliary binding summaries.
- `collect_all_refs` is useful to other analyses that only need the raw reference collector without the full classification pipeline.

## Risks
- The tuple-heavy interface is hard to use correctly without positional knowledge.
- The signature does not name the semantics of each nested list beyond comments, so accidental misuse is plausible.

## Test/Build Signals
- Interface mismatches are compile-time visible.
- Integration tests should assert both the rewritten rule metadata and the auxiliary tuple contents, because consumers may depend on either.
