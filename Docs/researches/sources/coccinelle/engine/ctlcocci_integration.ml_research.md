# Research: sources/coccinelle/engine/ctlcocci_integration.ml

## Purpose
This module adapts Coccinelle matching data and control-flow graphs to the generic CTL satisfiability engine. It labels CFG nodes with predicate matches, normalizes flow graphs to satisfy CTL engine assumptions, defines environment equality/merge semantics for CTL variable bindings, and converts CTL satisfiability results back into Coccinelle transformation information.

## Important APIs and Data Structures
- `labels_for_ctl`: main labeling function from predicates to matching CFG nodes plus substitution environments.
- `fix_flow_ctl`: exported CFG normalizer that wraps `fix_flow_ctl2`.
- `model_for_ctl`: builds the CTL model tuple `(flow, labels, quicklabels, states)` expected by the wrapped engine.
- `type pred = Lib_engine.predicate * Ast_cocci.meta_name Ast_ctl.modif`: CTL predicate paired with modification metadata.
- `mysat`: exported satisfiability entry point, wrapping `mysat2` in profiling.
- `same_env`: exported top-level environment comparison for plain `metavars_binding`.
- `module ENV`: equality/merge rules for CTL binding values, including special handling for nested position ranges, type equality via `C_vs_c.eq_type`, and label compatibility/merging.
- `module CFG`: adapter from `Control_flow_c` graphs to the graph operations required by `Wrapper_ctl.CTL_ENGINE_BIS`.
- `module WRAPPED_ENGINE = Wrapper_ctl.CTL_ENGINE_BIS (ENV) (CFG) (PRED)`: the actual CTL solver instance specialized for Coccinelle data.

## Control Flow
The file starts with debug-only printers for predicates, result nodes, and isomorphism usage. `labels_for_ctl` then performs the first major phase: for a given predicate, it scans CFG nodes and emits every node where that predicate holds. Matching behavior is predicate-specific:
- `Lib_engine.Match re` delegates structural matching to `Pattern_c.match_re_node` and wraps returned metavariable substitutions as `NormalMetaVal`.
- Structural control predicates such as `InLoop`, `TrueBranch`, `After`, `Goto`, `Return`, `Top`, and `Exit` are implemented by scanning CFG nodes and checking `Control_flow_c.node` constructors.
- Label-oriented predicates (`Label`, `BCLabel`, `PrefixLabel`) compute label values from CFG helpers and bind them into the substitution environment.
- `BindGood` and `BindBad` bind synthetic good/bad markers across all nodes.

`quick_labels_for_ctl` is a cheaper prefilter used by `model_for_ctl`. It short-circuits impossible predicate matches when positive inherited position variables cannot be satisfied, otherwise it either runs a cheap `Pattern_c.match_re_node` existence check or returns `true` for non-`Match` predicates.

The second major phase is CFG repair. `fix_flow_ctl2` mutates the input flow so every relevant node has at least one successor, adds self-loops to top/end/exit nodes, removes `CaseNode` and `Enter` nodes through `F.remove_one_node`, deletes unused `ErrorExit`, and introduces synthetic `Fake` loop nodes for dead code with no predecessors. This compensates for assumptions made by the CTL SAT algorithm, especially around `AX` and total successor relations.

The final phase is satisfiability and post-processing. `mysat2` converts plain bindings to CTL bindings, invokes `WRAPPED_ENGINE.satbis`, optionally checks path reachability with `Check_reachability.check_reachability`, postprocesses transformation info via `Postprocess_transinfo.process`, coalesces repeated position/comment bindings, strips declaration-link information from several bound AST categories, deduplicates environments, and returns the transformation info plus resulting environments.

## Dependencies
- `Common`: pretty-print helpers, profiling, list utilities, deduplication.
- `Control_flow_c` (`F`): CFG structure, node predicates, graph mutation.
- `Pattern_c`: node-level rule-element matching used during labeling.
- `Lib_engine`: predicate types, model shape, binding representations, transformation info structures.
- `Ast_cocci`, `Ast_ctl`, and `Ast_c`: rule elements, modifier metadata, and metavariable values.
- `Pretty_print_engine` and `Pretty_print_cocci`: debug and iso reporting.
- `Wrapper_ctl`, `Check_reachability`, and `Postprocess_transinfo`: CTL solving and result cleanup.
- `C_vs_c` and `Lib_parsing_c`: used indirectly in environment equality and binding stripping.
- Global flags from `Flag_matcher`, `Flag`, and `Flag_parsing_cocci`: alter debugging and consistency checks.

## Integration Points
- `model_for_ctl` is the handoff point from the matcher side into the generic CTL engine.
- `labels_for_ctl` integrates directly with `Pattern_c.match_re_node`, so structural SmPL matching and temporal CTL reasoning meet in this file.
- `ENV` and `CFG` are the specialization boundary for `Wrapper_ctl.CTL_ENGINE_BIS`.
- `mysat` is the result-return boundary back to higher-level transformation logic, converting generic CTL outputs into `Lib_engine.numbered_transformation_info` and cleaned metavariable environments.

## Risks
- `fix_flow_ctl2` mutates graphs and removes nodes to satisfy solver assumptions. Any mismatch between the normalized graph and the original semantics can change temporal results.
- Environment equality is intentionally permissive for positions and labels. That helps merge compatible states but can also collapse distinctions if upstream invariants change.
- `labels_for_ctl` mixes exact node-shape checks with delegated structural matching. Bugs in either side can produce incorrect predicate labeling that the CTL engine will treat as ground truth.
- Several behaviors are governed by global flags, especially reachability checking and debug output, so runtime semantics are not entirely local to this module.
- Result cleanup strips some binding information and deduplicates environments. That reduces noise but can hide provenance differences that matter to debugging.

## Test/Build Signals
- `print_bench` delegates to the wrapped CTL engine, indicating performance measurement is part of normal integration use.
- Extensive profiling wrappers (`fix_flow_ctl`, `mysat`) suggest this code is performance-sensitive and exercised in end-to-end runs.
- There are no inline tests here; the strongest signals are the exported API, the generic-engine instantiation, and the defensive graph sanity check that fails if any node ends up without successors.
