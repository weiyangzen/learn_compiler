# Research: sources/coccinelle/engine/pattern_c.ml

## Purpose
This module matches SmPL rule elements against concrete C CFG nodes and AST fragments. It provides the matcher-side instantiation of the large `Cocci_vs_c.COCCI_VS_C` functor.

## Important APIs/Data Structures
- `xinfo` carries enabled/disabled isomorphism flags for optional-storage, qualifiers, formatting, declarer semicolons, attributes, and aggregate initialization.
- `XMATCH.tin` holds both current bindings and inherited bindings.
- Custom combinators (`>>=`, `>|+|>`, `>||>`, `>&&>`, `mnot`) support nondeterministic matching that can return multiple environments.
- `check_add_metavars_binding`, `pos_variables`, and `envf` implement metavariable binding and positional/com\-ment metavariable propagation.
- `match_re_node` is the exported matcher over a `rule_elem`, CFG node, and inherited environment.

## Control Flow
The file builds a matcher algebra for the `Cocci_vs_c` functor. Traversal helpers like `cocciExp`, `cocciTy`, `cocciId`, and `cocciInit` walk concrete ASTs under a CFG node using `Visitor_c` and accumulate successful matches. Token and distribution helpers compute source ranges, attach `mcodekind` position data, and bind position/comment metavariables. `match_re_node2` constructs the initial matcher state from `dropped_isos`, runs `MATCH.rule_elem_node`, and strips the concrete-node payload down to `(matched_rule_elem, binding)` results.

## Dependencies
It depends heavily on `Common`, `Flag_matcher`, `Ast_cocci`, `Ast_c`, `Visitor_c`, `Lib_parsing_c`, `Cocci_vs_c`, `C_vs_c`, `Parse_c`, `Parser_c`, `Flag`, and CFG types through `Control_flow_c`. The file is tightly coupled to both SmPL AST semantics and the concrete parsed C representation.

## Integration Points
This is the main matching backend consumed by the higher-level engine when checking whether a rule element matches a concrete control-flow node. Its binding format is the `Lib_engine.metavars_binding` used later by `postprocess_transinfo.ml` and `transformation_c.ml`.

## Risks
The global `constraint_checker` must be initialized externally; otherwise some paths fail with `"unbound constraint_checker"`. Matching is intentionally nondeterministic and can generate many bindings, so performance and duplicate-binding suppression are significant concerns. The global flag refs from `Flag_matcher` directly alter traversal depth and path-consistency behavior, which can change semantics across runs.

## Test/Build Signals
There are no local tests in this file, but it is central to semantic patch execution and therefore exercised by end-to-end `spatch` runs. Build success also confirms that the `Cocci_vs_c` functor contract still matches the matcher implementation.
