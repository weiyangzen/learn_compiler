# Research: sources/coccinelle/parsing_cocci/function_prototypes.ml

## Purpose
`function_prototypes.ml` synthesizes extra semantic-patch rules for function prototypes derived from function definitions. It compares minus-side function definitions against plus-side definitions, builds prototype-shaped patterns, merges plus changes into those prototypes, and emits an auxiliary rule that can match prototype-only declarations consistently with the original rule.

## Important APIs/Data Structures
- `process` is the exported orchestration entry point.
- `collect_function`, `collect_functions`, and `get_all_functions` extract function definitions and produce synthetic prototype declarations.
- `align` pairs minus and plus functions by name, using fallback matching when lists drift.
- `fresh_names`, `drop_names`, and `no_names` manipulate parameter naming to produce permissive prototype variants and deletion-only cases.
- `merge` runs `Compute_lines.compute_lines`, `Context_neg.context_neg`, and `Insert_plus.insert_plus` on synthetic prototype trees.
- Helper type `id = Id of string | Meta of Ast.meta_name` supports name extraction across concrete and metavariable identifiers.

## Control Flow
- The module first mines function definitions from the minus and plus top-level lists.
- `align` determines which minus function definitions have corresponding plus-side prototypes and filters to cases whose stripped prototypes changed.
- For each aligned pair, `make_rule` may generate multiple prototype patterns: a direct merged version and a more permissive name-dropped version; if there is no plus counterpart it creates a deletion-only prototype via `no_names`.
- `process` reattaches original function definitions into the minus tree, accumulates any fresh metavariable declarations needed for synthetic parameters, and emits either no extra rule, a single prototype rule, or a disjunction-based prototype rule.

## Dependencies
- Depends on `Ast0_cocci`, `Ast_cocci`, `Visitor_ast0`, `Visitor_ast0_types`.
- Calls into `Iso_pattern.rebuild_mcode`, `Compute_lines`, `Context_neg`, `Insert_plus`, and `Ast0toast`.
- Relies on `Ast0` string-attachment fields when moving parameter-name text onto types.

## Integration Points
- This pass extends the rule set during parsing/normalization; callers receive both an updated original rule bundle and an optional new `Ast.CocciRule`.
- The generated prototype rule is dependent on the original rule name via `Ast.ExistsDep(Ast.Dep rule_name)`.
- Later matching code benefits because prototypes that correspond to changed definitions can be handled explicitly.

## Risks
- Name alignment is heuristic and order-sensitive; complex reordering or duplicate names can produce surprising prototype associations.
- The module assumes many restricted AST shapes, with several `failwith` cases for unsupported identifier, type, or declaration patterns.
- It is tightly coupled to `Compute_lines`, `Context_neg`, and insertion semantics; any metadata regression there will affect prototype synthesis.

## Test/Build Signals
- Good regression cases include renamed parameters, missing plus-side definitions, overloaded or duplicated function names, and prototype-only transformations.
- Compile-time coverage is decent because the code matches concrete `Ast0` constructors explicitly.
- Integration tests should confirm both the returned rewritten minus rule and the optional generated `proto for <rule>` rule.
