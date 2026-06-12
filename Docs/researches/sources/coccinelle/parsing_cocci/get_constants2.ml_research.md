# Research: sources/coccinelle/parsing_cocci/get_constants2.ml

## Purpose
This module extracts a boolean formula of required lexical constants from `Ast_cocci.rule` values so Coccinelle can pre-filter candidate source files before full semantic-patch matching. It computes requirements from rule bodies, metavariable inheritance, and rule dependencies, then translates the result into scanner-specific query formats for grep, glimpse, cocci-grep/git-grep, and idutils.

## Important APIs/data structures
- `type combine = And | Or | Not | Elem | False | True`: internal formula language for required constants and dependency outcomes.
- `dep2c : combine -> string`: debugging/diagnostic pretty-printer for formulas.
- `interpret_glimpse`, `interpret_grep`, `interpret_cocci_git_grep`, `interpret_idutils`: convert `combine` formulas into backend-specific query payloads.
- `do_get_constants`: visitor-based collector over SmPL AST nodes; combines lexical constants, keyword requirements, metavariable constraints, and inherited dependencies.
- `dependencies`: maps rule dependency ASTs into `combine` formulas using the current environment of previously processed rules.
- `run`: folds over all rules, accumulates dependency environment, and merges per-rule constant requirements.
- `get_constants`: public entrypoint; returns all scanner outputs as a 4-tuple.

## Control flow
1. `run` processes rules in order, carrying `(rest_info, env, locals)`.
2. For script rules, it synthesizes extra dependencies from inherited metavariables without default initializers.
3. For semantic-patch rules, it resolves rule dependencies via `dependencies`.
4. If a rule is eligible, `rule_fn` invokes `do_get_constants` on each top-level rule element, first preferring minus/context code and then retrying with plus-only constants when needed.
5. `do_get_constants` walks identifiers, types, expressions, declarations, directives, statements, etc., producing a `combine` formula. Constants may be kept, dropped, or replaced with inherited-rule constraints depending on context.
6. `get_constants` post-processes the final formula into scanner-specific representations according to `Flag.scanner` and `Flag.worth_trying_opt`.

## Dependencies
- `Ast_cocci` and `Visitor_ast` drive AST inspection.
- `Str` is used to build regexps for cocci-grep/git-grep backends.
- `Common`, `Pretty_print_cocci`, `Flag`, `Flag_parsing_cocci`, and `Cocci_grep` provide set helpers, debug output, runtime configuration, and CNF splitting.
- The logic assumes rule dependency semantics exposed through `Ast` constructors such as `Dep`, `AndDep`, `ExistsDep`, and related forms.

## Integration points
- Feeds pre-filtering stages that choose candidate source files before expensive matching.
- Its grep/glimpse/idutils/cocci-grep outputs are consumed by scanner-selection logic outside this file.
- The dependency environment it constructs mirrors rule ordering, so later rules inherit filtering constraints from earlier rules.
- Debug mode uses `Pretty_print_cocci.dependency` and `dep2c` to explain why a rule contributes or is skipped.

## Risks
- `interpret_cocci_git_grep` can give up with `TooMany` when OR expansion exceeds `max_cnf`, reducing optimization strength.
- `False` at the top level triggers a hard failure with an error suggesting no applicable rules or missing virtual rules.
- Several cases intentionally drop information, especially strings, chars, numbers, optional nodes, and some plus-code cases; this avoids false precision but can weaken filtering.
- The comments explicitly question some heuristics around plus-created constants and dependency propagation, so edge cases may be conservative or imperfect.
- Multiple `failwith` branches assume impossible AST shapes; malformed intermediate trees would crash rather than degrade gracefully.

## Test/build signals
- This file is heavily parameterized by `Flag.scanner`, `Flag.worth_trying_opt`, and `Flag_parsing_cocci.debug_parse_cocci`, indicating it is exercised through parser/matcher integration rather than unit tests here.
- The presence of both `.ml` and `.mli` indicates the public contract is compiled against consumers.
- Debug hooks (`debug_parse_cocci`) and explicit failure messages are the main observable validation signals in this file.
