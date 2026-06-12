# Research: sources/coccinelle/popl09/asttopopl.ml

## Purpose
Lowers supported `Ast_cocci` code into the richer `popl09` intermediate representation.

## Important APIs/Data Structures
Exports `top`, with internal helpers `term`, `stm`, `dots_bef_aft`, and `stm_list`. It produces `Past.Atomic`, `Past.IfThen`, `Past.Term`, `Past.DInfo`, and `Past.Or` nodes.

## Control Flow
`top` accepts only `Ast.CODE`. `stm` handles atomic statements, `if-then` with restricted bodies, disjunctions, dots, and context-only nests. `term` accepts a larger subset than the older POPL variant, including returns, `MetaStmt` in `if` bodies, and disjunctive rule elements. Dots-adjacent brace metadata is extracted via `Ast.get_dots_bef_aft`.

## Dependencies
Depends on `Ast_cocci`, `Ast_popl`, `Pretty_print_cocci`, and `Format` for diagnostics.

## Integration Points
It is the front door for the `popl09` pipeline and feeds directly into `insert_quantifiers` and `popltoctl`.

## Risks
The accepted subset is still narrow and enforced with runtime `failwith`. The translation also assumes context nests and specific statement shapes, so unsupported inputs will fail abruptly.

## Test/Build Signals
Compilation checks type compatibility. Behavioral signal is successful lowering of supported `if`, dots, and simple statement forms.
