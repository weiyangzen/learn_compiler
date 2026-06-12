# Research: sources/coccinelle/parsing_cocci/index.ml

## Purpose
This module assigns stable integer signatures to `Ast0_cocci` constructors. The resulting `int list` values act as structural indexes or discriminators for AST nodes, especially around matching or lookup where constructor identity matters more than full contents.

## Important APIs/data structures
- `dots` and specialized wrappers like `expression_dots`, `statement_dots`, `declaration_dots`: encode dot-list nodes, distinguishing empty dots by source line.
- Constructor classifiers such as `ident`, `expression`, `assignOp`, `binaryOp`, `typeC`, `declaration`, `field`, `initialiser`, `statement`, `forinfo`, `case_line`, `string_fragment`, `attribute`, `attr_arg`, and `top_level`.
- Each exported function maps one AST family to a unique integer code list.

## Control flow
1. Callers choose the classifier matching the node family.
2. The function pattern-matches on `Ast0.unwrap`.
3. It returns a hard-coded constructor code, sometimes with extra data:
   - dot nodes prepend a family tag and then encode either `0` or the starting line for empty dot lists,
   - most ordinary constructors return a singleton code list,
   - impossible wrapper nodes like `AsExpr`, `AsType`, `AsDecl`, etc. fail immediately.

## Dependencies
- `Ast0_cocci` provides the parser AST and accessors such as `unwrap`, `get_info`, and `pos_info`.
- `Ast_cocci` is referenced for some constructor families and comments, but most work is on `Ast0`.

## Integration points
- The `.mli` exports all classifier functions, so other parsing/matching phases can derive node signatures without depending on full pattern matching themselves.
- Empty-dot special handling suggests the indexes are used where matching an empty repetition must be distinguished from a non-empty one.
- The file comment says it is for creating an index for each constructor, indicating use in lookup tables or structural comparisons.

## Risks
- The integer assignments are manual and sparse; adding new AST constructors requires careful maintenance to avoid collisions or stale comments.
- Several cases fail on wrappers marked “not possible”; if upstream normalization changes, these assumptions can break.
- Comments note the approach “doesn't really work” in some repeated-term cases, especially same-line identical terms without token subterms.
- Codes are not self-describing, so debugging requires this source file.

## Test/build signals
- Coverage is largely compile-time: exhaustive pattern matches surface constructor drift when AST variants change.
- The paired `.mli` exposes the classifier set explicitly, so missing new classifiers become a build-time concern.
- Source comments document the current maximum code and some unused slots, which acts as lightweight maintenance guidance rather than executable tests.
