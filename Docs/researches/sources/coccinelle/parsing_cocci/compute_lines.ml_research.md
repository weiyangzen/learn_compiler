# Research: sources/coccinelle/parsing_cocci/compute_lines.ml

## Purpose
`compute_lines.ml` is the main `Ast0_cocci` normalization pass that computes logical start/end lines, propagates token attachment metadata, and assigns coherent boundary information to expressions, statements, dots lists, and top-level rule fragments. Later parsing and transformation passes rely on these enriched `info` records rather than re-deriving layout from raw tokens.

## Important APIs/Data Structures
- `compute_lines : bool -> Ast0_cocci.rule -> Ast0_cocci.rule` is the top-level entry point for rule lists.
- `compute_statement_lines` and `compute_statement_dots_lines` provide narrower entry points for isolated statement trees.
- `mkres` and `mkmultires` rebuild wrapped AST nodes with merged `Ast0.info`, especially `pos_info`, `attachable_start/end`, and `mcode_start/end`.
- `promote_mcode`, `promote_to_statement_start`, and `promote_to_statement_end` turn token metadata into statement-level boundary markers.
- Global refs `in_nest_count` and `inherit_attachable` control special behavior for nested minus code and plus-code distribution.

## Control Flow
- The pass is a hand-written recursive descent over `Ast0` categories such as `expression`, `statement`, `typeC`, `initialiser`, `case_line`, and `top_level`.
- Each branch computes child nodes first, then synthesizes parent position information from the leftmost and rightmost meaningful children.
- Dots lists are handled by `dot_list`/`dots`, which skip leading minus dots when deciding inherited line and attachment state.
- Disjunction and conjunction nodes are routed through `do_disj`, which marks separators as non-attachable and combines branch metadata.
- Statement handling contains many structural adjustments for constructs whose trailing metadata is stored outside the main child subtree, such as `if`, `for`, `while`, function declarations, and `#define`.

## Dependencies
- Depends directly on `Ast0_cocci` and `Ast_cocci`.
- Consumes `Ast0` constructors and mutators such as `unwrap`, `rewrap`, `get_info`, `set_info`, `set_dots_bef_aft`, and `get_mcode_mcodekind`.
- Encodes assumptions about prior parser lowering, eg `OTHER`/`TOPCODE` having been eliminated before `top_level`.

## Integration Points
- `context_neg.ml` uses `Compute_lines.compute_statement_dots_lines` while realigning plus fragments.
- `function_prototypes.ml` invokes `Compute_lines.compute_lines true` before minus/plus prototype merging.
- Any pass that inspects `logical_start`, `logical_end`, attachment flags, or promoted token boundaries depends on this module having run first.

## Risks
- The pass is stateful: `in_nest_count` and `inherit_attachable` are global refs, so reentrancy or accidental interleaving would be unsafe.
- Many branches encode layout-sensitive hacks, especially around nests, distributed plus code, and function declarations; behavior can regress if AST shapes change.
- Several comments explicitly call out uncertainty, eg `New`, `Switch`, and top-level function boundary hacks, indicating fragile semantics.

## Test/Build Signals
- No local tests are embedded here.
- Build correctness depends on exhaustive pattern matches against current `Ast0` variants; AST evolution will surface as compile-time breakage or runtime `failwith`.
- Useful validation targets are parsing/insertion workflows that exercise disjunctions, nests, function definitions, `#define`, and prototype handling because those are the most specialized paths.
