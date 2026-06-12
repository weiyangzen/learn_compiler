# Research: sources/gcc/gcc/algol68/a68-low-decls.cc

## Purpose
`a68-low-decls.cc` lowers Algol 68 declarations into GCC declarations plus initialization expressions. It handles mode declarations, variables, identities, procedure declarations, procedure variables, operator declarations, and declaration-list sequencing.

## Important APIs and data structures
- Mode declarations: `a68_lower_mode_declaration`.
- Variables and identities: `a68_lower_variable_declaration`, `a68_lower_identity_declaration`.
- Declaration-list orchestration: `a68_lower_declaration_list`.
- Procedure/operator declarations: `a68_lower_procedure_declaration`, `a68_lower_procedure_variable_declaration`, `a68_lower_brief_operator_declaration`, `a68_lower_operator_declaration`, `a68_lower_priority_declaration`.
- Declaration constructors from `a68.h`: `a68_make_variable_declaration_decl`, `a68_make_identity_declaration_decl`, `a68_make_proc_identity_declaration_decl`.
- Generator/assignment/ascription helpers: `a68_low_generator`, `a68_low_assignation`, `a68_low_ascription`, `a68_consolidate_ref`.
- Tax-table attachment through `TAX_TREE_DECL(TAX(node))`.

## Control flow
- Each declaration form first discovers the defining identifier/operator in the parse subtree, often recursively handling comma-chained declarations.
- Variable declarations create or reuse a `VAR_DECL`, add it to either the current range or public/module-export list, emit a `DECL_EXPR`, optionally allocate storage via a generator depending on `LOC`/`HEAP`/`STATIC` and row-ness, then optionally append an assignment from the initializer unit.
- Identity declarations similarly create/reuse a declaration, emit a `DECL_EXPR`, lower the initializer, consolidate references, ascribe it into the declaration, and mark the declaration constant when the initializer tree is constant.
- Procedure declarations delegate routine-body lowering to the routine-text handler using context fields `proc_decl_identifier` and `proc_decl_operator`.
- Procedure-variable declarations lower a routine text to a function pointer, create a variable declaration, and initialize it, taking `HEAP` qualifiers into account.
- Declaration lists fold left/right child results into nested `COMPOUND_EXPR`s, using integer zero placeholders when a sub-declaration has no value expression.

## Dependencies
- GCC declaration/layout APIs and core tree builders.
- `a68.h` for node metadata, scope insertion, public/module declaration vectors, routine/generator helpers, and semantic flags such as `HEAP`, `PUBLIC_RANGE`, and `NEST_PROC`.

## Integration points
- Consumes mode trees prepared by `a68-low-moids.cc` and storage generators from `a68-low-generator.cc`.
- Exposes finished declarations to range management and ultimately to `pushdecl`/global wrapup in `a68-lang.cc`.
- Connects parsed public/module declarations to `A68_MODULE_DEFINITION_DECLS` for later export handling.

## Risks
- The file leans on tax-table preannotation for modes, heap qualifiers, and procedure-identity distinctions; bad semantic analysis upstream will surface here as wrong declaration shape rather than graceful recovery.
- `a68_lower_declarer` is intentionally unreachable, so callers must never treat declarers as normal expression nodes in this phase.
- Storage-allocation behavior differs sharply across `LOC`, `HEAP`, and `STATIC`, especially for rows and refs; regressions here would change observable lifetime/aliasing semantics.

## Test/build signals
- `gcc_assert`/`gcc_unreachable` guard malformed parse shapes.
- Useful build signal is whether emitted declarations type-check and whether initializer expressions compose cleanly into `COMPOUND_EXPR`s.
- Public/module declarations being collected into `A68_MODULE_DEFINITION_DECLS` is an integration signal for later export processing.
