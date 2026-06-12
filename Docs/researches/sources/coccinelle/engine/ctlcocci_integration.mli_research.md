# Research: sources/coccinelle/engine/ctlcocci_integration.mli

## Purpose
This interface exposes the public CTL integration surface for Coccinelle’s engine layer. It defines how callers obtain node labels for predicates, normalize CFGs for CTL evaluation, build CTL models, invoke satisfiability, inspect benchmarking output, and compare top-level metavariable environments.

## Important APIs and Data Structures
- `labels_for_ctl`:
  - Inputs: dropped isomorphism names, CFG node list, current metavariable binding.
  - Output: `Lib_engine.label_ctlcocci`, the predicate-to-node labeling function expected by the CTL engine.
- `fix_flow_ctl : Control_flow_c.cflow -> Control_flow_c.cflow`:
  - Public graph-normalization hook used before or during CTL model construction.
- `model_for_ctl`:
  - Inputs: dropped isomorphisms, a control-flow graph, and current bindings.
  - Output: `Lib_engine.model`, the wrapped-engine model tuple.
- `type pred = Lib_engine.predicate * Ast_cocci.meta_name Ast_ctl.modif`:
  - Extends a predicate with modifier metadata needed by CTL/Coccinelle integration.
- `mysat`:
  - Inputs: CTL model, CTL formula plus predicate side tables, and a `(rulename, used_after, binding)` triple.
  - Output: transformation info, a boolean indicating whether any states were returned, the original binding, and derived environment list.
- `print_bench : unit -> unit`: exposes solver benchmarking.
- `same_env`: top-level equality over plain `Ast_c.metavar_binding_kind` association lists.

## Control Flow
The interface suggests a straightforward orchestration sequence:
1. Build or normalize a CFG with `fix_flow_ctl`.
2. Convert it into a CTL model using `model_for_ctl`, which internally depends on `labels_for_ctl`.
3. Evaluate a CTL formula with `mysat`.
4. Optionally print performance information with `print_bench`.

`labels_for_ctl` is exposed separately, which implies some callers may need direct labeling access without running the full satisfiability pipeline.

## Dependencies
- `Control_flow_c` supplies the CFG types used by both labeling and normalization.
- `Lib_engine` defines the labeling function type, model type, CTL formula structures, metavariable lists, bindings, and transformation result types.
- `Ast_cocci`, `Ast_ctl`, and `Ast_c` appear in the exported predicate and environment signatures.

## Integration Points
- This module is the public boundary between the engine’s control-flow world and the generic CTL solver.
- The `mysat` signature shows it is used directly by higher-level rule evaluation code that already tracks rule names, used-after metavariables, and existing bindings.
- `same_env` is exported specifically “for the top level,” indicating outside callers need to compare environments without depending on the internal `ENV` module.

## Risks
- The interface exposes complex composite types from `Lib_engine` but hides the internal normalization and cleanup logic, so callers must trust invariant preservation.
- `labels_for_ctl` and `model_for_ctl` both depend on dropped-isomorphism lists and current bindings; inconsistent caller inputs can lead to subtle predicate-labeling differences.
- `mysat` returns both original and derived environments, which is useful but easy for callers to misuse if they do not understand which binding set should drive later transformations.

## Test/Build Signals
- The exported surface is compact and integration-oriented, which suggests this module is validated through end-to-end CTL matching rather than isolated unit tests.
- Presence of `print_bench` indicates benchmark visibility is considered part of the maintained API, not just a private debugging aid.
