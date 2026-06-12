# Research: sources/coccinelle/parsing_cocci/top_level.ml

## Purpose
`top_level.ml` reorganizes raw AST0 rule content into a top-level list containing either declarations or code dots. It resolves ambiguity around variable declarations by using a heuristic based on whether code dots appear elsewhere.

## Important APIs/data structures
- `top_level : bool -> Ast0_cocci.rule -> Ast0_cocci.rule` is the main classifier; the boolean means "must be code".
- `clean : Ast0_cocci.rule -> Ast0_cocci.rule` normalizes any `TOPCODE` markers back to ordinary `CODE`.
- Internal helpers include `is_toplevel`, `scan_code`, and `scan_top_decl`.
- It constructs `Ast0.NONDECL`, `Ast0.CODE`, and `Ast0.TOPCODE` wrappers around `Ast0.statement` lists.

## Control flow
- `scan_code` consumes consecutive `Ast0.OTHER` entries from the front of the list and classifies them as `NONDECL`, `TOPCODE`, or `CODE`.
- If a front segment is classified, `top_level` then consumes consecutive explicit top-level declarations with `scan_top_decl`.
- The function recurses on the remainder until the whole list is partitioned.
- `clean` is a final normalization pass that erases the `TOPCODE` distinction by rewriting it to `CODE`.

## Dependencies
- Depends only on `Ast0_cocci`.
- The module assumes it runs before `compute_lines`, as stated in the comment, and therefore that complex terms still carry `Ast0.default_info`.

## Integration points
- This pass belongs early in AST0 normalization, before line computation and before later passes that assume top-level content has already been bucketed into declaration-vs-code containers.
- `must_be_code` allows callers to force ambiguous declarations into code contexts when required by the surrounding parser mode.

## Risks
- The variable-declaration heuristic is lossy by design and may misclassify edge cases.
- `scan_code` only groups consecutive `OTHER` nodes, so malformed or unexpected ordering upstream may lead to surprising partitions.
- The implementation assumes parsing preserved enough shape information for `is_toplevel` to be reliable.

## Test/build signals
- No direct tests are embedded, but any parser fixture exercising mixed top-level code and declarations should pass through here.
- Build signals are compile-time only for the AST0 constructors referenced.
