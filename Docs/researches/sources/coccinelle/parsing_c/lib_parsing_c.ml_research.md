# Research: sources/coccinelle/parsing_c/lib_parsing_c.ml

## Purpose
This module is a utility layer over `Ast_c` and `Visitor_c`. It normalizes AST nodes by stripping varying levels of source metadata, extracts `Ast_c.info` collections from many node kinds, computes source ranges, and provides a few convenience traversals over parsed statements and function definitions.

## Important APIs/Data Structures
- Visitor builders: `strip_info_visitor`, `strip_inh_info_visitor`, `semi_strip_info_visitor`, `real_strip_info_visitor`.
- AST normalization functions: `al_*`, `al_inh_*`, `semi_al_*`, `real_al_*`.
- Info extraction functions: `extract_info_visitor`, `ii_of_*`.
- Position/range helpers: `max_min_ii_by_pos`, `max_min_ii_by_pos_filtered`, `info_to_fixpos`, `lin_col_by_pos`, `range_of_origin_ii`.
- Small semantic helpers: `names_of_parameters_in_def`, `stmt_elems_of_sequencable`.

## Control Flow
- Normalization functions all route through visitor specializations that rewrite `Ast_c.info` and expression type metadata in controlled ways.
- `extract_info_visitor` builds generic collectors reused by the `ii_of_*` family.
- Range helpers reduce extracted info lists into min/max positions, optionally filtering fake tokens.
- Convenience functions at the end pull parameter names or flatten statement-sequencable wrappers.

## Dependencies
- Heavily depends on `Ast_c`, `Ast_cocci`, `Visitor_c`, `Control_flow_c`, `Common`, and `Flag`.
- Uses the AST visitor infrastructure rather than bespoke recursion.

## Integration Points
- `includes_cache.ml` uses `al_fields` and `al_ii` when storing normalized struct definitions.
- `parsing_hacks.ml` uses `max_min_ii_by_pos` to synthesize fake comma tokens.
- Any matching or comparison phase that wants metadata-insensitive ASTs can use the `al_*` family.

## Risks
- The many abstraction levels make it easy to pick the wrong normalization function and accidentally drop type or position information needed by downstream logic.
- Several helpers assume non-empty info lists and will fail on empty input.
- Visitor-based stripping is broad; AST shape changes in `Ast_c` can subtly affect abstraction results.

## Test/Build Signals
- The dense `.mli`/`.ml` pairing is the main signal that this is a shared utility module.
- There are no embedded tests; confidence comes from pervasive reuse and explicit comments about what metadata should be preserved.
