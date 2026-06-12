# Research: sources/coccinelle/parsing_cocci/re_constraints.ml

## Purpose
`re_constraints.ml` pushes eligible non-local script constraints down from rule scope to individual rule elements. This narrows where script constraints are stored when the needed metavariables are always available locally and the target rule element is disjunction-free.

## Important APIs/data structures
- `disj_free_table : (rule_elem, bool) Hashtbl.t` memoizes whether a rule element contains any disjunction form.
- `disj_free` checks a rule element for `Disj*` constructors across identifiers, expressions, types, declarations, fields, statements, and rule elements.
- `ok_for_all_rule_elems` validates that a given script constraint can be evaluated at every occurrence of its target metavariable.
- `update_for_all_rule_elems` rewrites matching rule elements by attaching `Ast.CstrScript(true, sc)` constraints.
- `remove` deletes migrated constraints from `Data.non_local_script_constraints`.
- `re_constraints : Ast_cocci.rule list -> Ast_cocci.rule list` is the public pass.

## Control flow
- The pass first groups non-local script constraints by rule name from `Data.non_local_script_constraints`.
- For each `Ast.CocciRule`, it iterates relevant constraints and checks whether every rule-element occurrence of the constrained variable also exposes all referenced parameters and avoids disjunctions.
- If so, it removes the rule-level constraint entry from global state and rebuilds the minirules with the constraint attached directly to eligible rule elements.
- Script-only rules are passed through unchanged.
- The memoized disjunction table is cleared at the end to avoid stale cross-run state.

## Dependencies
- Depends on `Ast_cocci` and `Visitor_ast` for AST traversal/rebuilding.
- Uses shared parser/analyzer state in `Data.non_local_script_constraints`.
- Uses `Pretty_print_cocci.rule_elem_to_string` and `Dumper.dump` for detailed failure diagnostics.

## Integration points
- `parse_cocci.ml` invokes `Re_constraints.re_constraints` near the end of semantic processing, after free-variable analysis has already populated the needed metadata.
- The pass refines how later consumers will find script constraints: at rule-element granularity when safe, otherwise still in the non-local table.

## Risks
- The logic depends on accurate free-variable metadata from previous passes (`Ast.get_minus_nc_fvs`), so stale or incomplete metadata can misclassify constraints.
- Validation failures raise `failwith` with diagnostic strings, which can abort processing rather than gracefully leave the constraint at rule scope.
- Because it mutates shared global state in `Data.non_local_script_constraints`, ordering and repeated invocation matter.

## Test/build signals
- Good regression tests should cover both successful constraint pushing and blocked cases involving missing parameters or disjunctions.
- The memoization table and global-table mutation indicate multi-rule integration tests are more meaningful than isolated unit tests.
