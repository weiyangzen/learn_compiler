# Research: sources/coccinelle/engine/check_reachability.ml

## Purpose
A consistency checker that validates whether nodes marked for modification are reachable through compatible control-flow witness paths. It helps detect ambiguous or inconsistent transformations after CTL matching.

## Important APIs/Data Structures
- Key pieces include `build_modified`, `create_formulas`, the `PRED`/`ENV`/`CFG` modules used to instantiate `Ctl_engine.CTL_ENGINE`, `test_formula`, and the exported `check_reachability` function.
- Visible OCaml definitions and type/module names include `modified`, `build_modified`, `loop`, `cell`, `create_formulas`, `match_node`, `match_roots`, `or_roots`, `nonroot`, `print_predicate`, `eq_mvar`, `eq_val`, `merge_val`, `print_mvar`, `print_value`, `predecessors`, `successors`, `direct_predecessors`, `direct_successors`, `extract_is_loop`.

## Control Flow
The module first builds a `modified` hash table from witness trees, then synthesizes backward CTL formulas per modified node, instantiates a `Ctl_engine` environment over the control-flow graph, evaluates those formulas against the CFG, and finally emits warnings or raises failures when a node can be reached through inconsistent paths.

## Dependencies
- It depends on `Ast_ctl`, `Wrapper_ctl`, `Control_flow_c`, `Ctl_engine`, and several global flags used to tune CTL evaluation behavior.

## Integration Points
The file integrates with Coccinelle's core OCaml engine, either as a public interface, an internal translator/checker, or a build hook for that library.

## Risks
Engine modules rely on shared AST invariants, global flags, and cross-module assumptions; subtle upstream AST or control-flow changes can break correctness without obvious local errors.

## Test/Build Signals
Build confidence comes from successful OCaml compilation into the engine library and from broader `spatch` regression suites that exercise the exported translators and checkers transitively.
