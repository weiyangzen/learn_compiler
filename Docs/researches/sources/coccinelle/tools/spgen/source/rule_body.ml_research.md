# Research: sources/coccinelle/tools/spgen/source/rule_body.ml

## Purpose
Synthesizes the body of generated context rules by traversing the minus-rule AST, inserting positions, converting selected lines to star mode, and delegating mixed disjunction handling when necessary.

## Important APIs/Data Structures
- `type t = string list`
- `gen_combiner ~context_mode` builds a `Snapshot.t -> Snapshot.t` visitor
- Helpers `add_positions`, `mcode`, `whencodes`, `star_dotsstmtfn`
- Public `generate` and `print`

## Control Flow
The module constructs a state-transforming visitor over `Ast0`. Mcodes add text and positions into `Snapshot`; statement-dots logic decides where stars belong; top-level code may swap in a patch-aware combiner; disjunction nodes are routed through `Disj_generator`. Final output comes from `Snapshot.get_result`.

## Dependencies
Uses `Ast_cocci`, `Ast0_cocci`, `Visitor_ast0`, `Visitor_ast0_types`, `Ast_tostring`, `Snapshot`, `Position_generator`, `Disj_generator`, and `Detect_patch`.

## Integration Points
`Context_rule.generate` uses this module to obtain both the main context body and any auxiliary disjunction body.

## Risks
This is one of the most stateful parts of `spgen`. Correctness depends on subtle interactions between star mode, `no_gen`, whencode nesting, disjunction mode, and line-number tracking.

## Test/Build Signals
Its output is central to `spgen_test.ml`: regressions, parseability checks, and disjunction examples all exercise this module heavily.
