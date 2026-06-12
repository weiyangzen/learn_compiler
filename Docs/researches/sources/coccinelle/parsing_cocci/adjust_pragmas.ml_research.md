# Research: sources/coccinelle/parsing_cocci/adjust_pragmas.ml

## Purpose
This module relocates directive/comment payloads stored in `strings_before` and `strings_after` so pragmas/comments attach to structurally appropriate AST0 nodes. It corrects cases where end-of-statement annotations really belong to surrounding declarations, function headers, or control-structure `aft` markers.

## Important APIs/Data Structures
- `process : Ast0_cocci.rule -> Ast0_cocci.rule`: exported normalization pass.
- `left_mcode` and `right_mcode`: extract left- or right-attached pragma/comment strings from token metadata unless the token is `PLUS`.
- `update_before`, `update_before2`, `update_after`: inject extracted strings back into fake mcode or statement prefix/suffix locations while forcing `PLUS Ast.ONE`.
- Recursive selectors such as `right_statement`, `right_decl`, `left_ty`, `left_ident`, `left_attribute`, `left_decl`, and `left_fundecl`: find the structurally nearest legal attachment point.
- `Visitor_ast0.rebuilder_default ~stmt:statement ()`: generic AST0 rebuild traversal with a custom statement callback.

## Control Flow
- Helper functions first locate comments/pragmas on the right edge of declarations/statements or the left edge of types/identifiers/attributes.
- `call_right` centralizes the pattern of extracting pragma data, rebuilding the nested node, and rewrapping the original node.
- The exported `process` pass traverses statements bottom-up through the rebuilder, then post-processes selected statement forms:
- For `FunDecl` and `Decl`, it moves leading/trailing annotations onto the declaration header or surrounding fake tokens.
- For `IfThen`, `IfThenElse`, `While`, `ScopedGuard`, `For`, and `Iterator`, it lifts annotations from the rightmost child statement into the control-structure `aft` node.
- Unsupported or impossible shapes either return `None` or raise `failwith` when the author believes the path should be unreachable.

## Dependencies
- `Ast0_cocci`: wrapped AST0 node shapes and token metadata fields like `strings_before`/`strings_after`.
- `Ast_cocci`: uses `Ast.ONE` when manufacturing plus-side markers.
- `Visitor_ast0` and `Visitor_ast0_types`: traversal and rebuilding support.

## Integration Points
- This pass fits after parsing, when tokens still retain attached pragma/comment strings, and before consumers that expect those strings to live on canonical surrounding nodes.
- It cooperates with other AST0 normalization passes by preserving wraps and only relocating metadata fields rather than rebuilding semantic content.
- The `.mli` exposes only `process`, so callers interact with it as a pipeline stage, not as a general-purpose pragma API.

## Risks
- The implementation is heuristic and syntax-shape specific. New AST constructors or grammar extensions can leave pragma motion incomplete.
- Several branches use `failwith "not possible"` or similar assertions, so unexpected parser output becomes a hard runtime failure.
- Manufactured `PLUS Ast.ONE` markers are admitted as "not sure" in comments, indicating a pragmatic but potentially fragile representation choice.
- Returning `None` for many constructs means some annotations intentionally stay where they were; downstream assumptions must match that behavior.

## Test/Build Signals
- Compile-time signal: `adjust_pragmas.ml` must satisfy `adjust_pragmas.mli`.
- Behavioral signal: later phases that interpret `strings_before`/`strings_after` should see pragmas on control-structure `aft` nodes or declaration prefixes instead of buried right-edge tokens.
- There are no local tests, so regressions likely surface through semantic patch parsing/printing mismatches.

