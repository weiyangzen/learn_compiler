# Research: sources/coccinelle/engine/cocci_vs_c.ml

## Purpose
This implementation is the shared SmPL-versus-C comparison engine used by both pattern matching and transformation paths. Its opening comment states that it factors logic previously split between `pattern.ml` and `transformation.ml`, and it does so with a functor so the caller can supply mode-specific state threading, token tagging, constraint handling, and environment updates. The file also centralizes equality semantics for metavariable bindings and many AST-to-AST compatibility checks that let Coccinelle compare `Ast_cocci` fragments against `Ast_c` and `Control_flow_c` nodes.

## Important APIs and Data Structures
- `type sequence = Ordered | Unordered` and `seqstyle`: sequencing policy for list-like matching, with current code defaulting to ordered matching and selectively switching for initializer handling.
- `type include_requirement = IncludeMcodeBefore | IncludeMcodeAfter | IncludeNothing`: tracks how SmPL include directives should anchor relative to concrete C includes.
- `type info_ident = Function | LocalFunction | DontKnow`: classification hint passed into identifier matching.
- `equal_metavarval` and `equal_inh_metavarval`: exported equality predicates over `Ast_c.metavar_binding_kind`. The first uses normalized AST views (`Lib_parsing_c.al_*` and `C_vs_c.eq_type`) for ordinary bindings; the second uses inherited-position-aware normalization (`al_inh_*`, sometimes `real_al_*`) for inherited metavariables.
- `module type PARAM`: the key abstraction boundary. It requires a threaded input state `tin`, monadic result container `'a tout`, matcher combinators, token tagging functions, distribution functions for range-tagging metavariables, environment/constraint hooks, and feature flags such as optional storage and optional attributes.
- `module COCCI_VS_C (X : PARAM)`: the functorized engine. Its only exported matcher is `rule_elem_node`, but internally it defines the recursive family that compares expressions, declarations, statements, types, attributes, initializers, directives, macro fragments, and CFG nodes.
- Helper structures and values such as `minusizer`, `generalize_mcode`, `match_len_value`, `list_matcher`, `need_unordered_initialisers`, `split_icomma`, and `unsplit_initialiser` support token generalization and list/dots matching.

## Control Flow
The file starts by defining local comparison helpers for operators, storage classes, signs, structure/union kinds, and integral constants. It then builds binding equality on top of normalized AST projections. After that, it declares the `PARAM` interface and a large functor body.

Within `COCCI_VS_C`, execution is monadic. Small helpers wrap the caller-supplied combinators (`>>=`, `return`, `fail`, choice operators) and convert between SmPL dots and metavariable encodings. List-oriented constructs are handled by `list_matcher`, which tries exact element matches, metalist matches, and dot matches over prefixes/infixes while also coordinating comma handling and length constraints.

The recursive matcher family then descends through the Coccinelle AST and the corresponding C AST or CFG node shapes. The terminal exported entry point is `rule_elem_node`, which dispatches on `Ast_cocci.rule_elem` constructors and `Control_flow_c.node` variants. It tags matched tokens via `tokenf`, invokes deeper matchers for nested expressions/types/initializers, checks extra regular-expression constraints with `check_re_constraints`, and fails fast on unsupported or mismatched node kinds.

Several branches include mode-sensitive behavior. `fail2` returns monadic failure in `PatternMode` but raises `Impossible` in `TransformMode`, which means unsupported CFG node shapes are recoverable during matching but are considered invariant violations during transformation. Some branches also perform semantic normalization, such as special handling for `co_return`, unordered initializers, signedness simulation, and attribute matching under optional-feature flags.

## Dependencies
- `Common`: wrappers, list combinators, profiling helpers, `either`, tuple extraction, and utility operators.
- `Ast_cocci` (`A`) and `Ast_c` (`B`): the primary source and target AST definitions.
- `Control_flow_c` (`F`): target CFG nodes for statement-level rule-element matching.
- `Visitor_ast` and `Pretty_print_cocci`: imported for AST traversal/printing support.
- `Flag_matcher`: controls debug printing wrappers.
- `Lib_parsing_c`: normalizes AST nodes before equality checks.
- `C_vs_c`: type equality/merge logic for C types.
- `Run_ocamlcocci` and `Pycocci`: evaluate script-based constraints in `satisfies_script_constraint`.

## Integration Points
- The file is explicitly designed for `pattern.ml` and `transformation.ml`, which instantiate `PARAM` differently to reuse the same structural comparison logic.
- Callers inject constraint semantics through `constraint_checker`, `check_constraints`, `check_re_constraints`, and `envf`, so this file does not own metavariable environment policy outright.
- `rule_elem_node` is the likely bridge consumed by higher-level pattern engines such as `Pattern_c.match_re_node`, because it compares SmPL rule elements against concrete CFG nodes.
- Script constraints are integrated at match time through `Run_ocamlcocci` or `Pycocci`, making this file part of the semantic-filter pipeline rather than only syntactic matching.

## Risks
- The implementation is very large and recursive, with extensive constructor-by-constructor matching. Behavioral changes are easy to localize but hard to validate globally.
- `PatternMode` and `TransformMode` diverge on failure handling. A case that quietly backtracks in pattern matching can become an exception path in transformation.
- There are many `Impossible` and `failwith` sites, which suggests strong assumptions about AST shapes, token counts, and preprocessing normalization. Bad upstream invariants can surface as hard failures.
- Equality is intentionally normalization-based rather than purely structural. Changes in `Lib_parsing_c.al_*` or type-comparison behavior can silently broaden or narrow match compatibility.
- Some comments mark partial support or TODOs, including isomorphism handling, unsupported CFG node forms, and assumptions around list length or newline hints in initializer bindings.

## Test/Build Signals
- The file has no inline tests or standalone executable path.
- Use of `Common.profile_code`, `Flag_matcher.debug_engine`, and pretty printers indicates it is exercised inside larger matcher/integration test runs rather than unit-tested locally.
- Its `.mli` exports only the mode/equality helpers, the `PARAM` contract, and the `COCCI_VS_C` functor exposing `rule_elem_node`, which is a build signal that most of the implementation is intentionally internal and validated through downstream engines.
