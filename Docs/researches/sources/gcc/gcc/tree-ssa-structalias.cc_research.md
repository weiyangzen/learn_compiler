# Research: sources/gcc/gcc/tree-ssa-structalias.cc

## Purpose

`tree-ssa-structalias.cc` implements GCC's tree-based, constraint-driven points-to analysis. It builds inclusion constraints from GIMPLE, solves them to compute points-to sets, derives call-use and call-clobber summaries, supports both intraprocedural alias rebuilding and IPA PTA, and exposes the resulting information to the rest of GCC's alias pipeline.

## Important APIs and Data Structures

- Core solver state:
  - `variable_info_pool`
  - `final_solutions` and `final_solutions_obstack`
  - namespace-level globals from the header: `use_field_sensitive`, `in_ipa_mode`, `pta_obstack`, `oldpta_obstack`, `varmap`, `constraints`, `var_rep`, `stats`
- Implemented helper APIs exported via the header:
  - `first_vi_for_offset`
  - `first_or_preceding_vi_for_offset`
  - `determine_global_memory_access`
  - `fndecl_maybe_in_other_partition`
  - `new_var_info`
  - dump/debug helpers such as `dump_sa_stats` and `dump_sa_points_to_info`
- Solver/query support visible in this file:
  - `pt_solution_includes`, `pt_solution_includes_const_pool`
  - `pt_solutions_intersect`
  - `init_alias_vars`
  - `compute_points_to_sets`
  - `delete_points_to_sets`
  - `compute_may_aliases`
  - `ipa_pta_execute`
- Pass registration:
  - `pass_build_alias` / `make_pass_build_alias`
  - `pass_build_ealias` / `make_pass_build_ealias`
  - `pass_ipa_pta` / `make_pass_ipa_pta`
- Important supporting records:
  - `struct pt_solution ipa_escaped_pt` caches the whole-unit escaped-memory solution in IPA mode.
  - `struct vls_data` and `visit_loadstore()` participate in restrict/dependence-clique handling after points-to sets are computed.

## Control Flow

- High-level algorithm:
  - The file header describes a classic inclusion-based analysis: build direct/copy/complex constraints, solve them over a graph, and iterate until solution sets stabilize.
- Intraprocedural setup:
  - `compute_may_aliases()` is the function-local driver. If IPA PTA is already available (`cfun->gimple_df->ipa_pta`), it skips recomputation and only dumps existing info.
  - Otherwise it calls `compute_points_to_sets()`, then `compute_dependence_clique()`, then `delete_points_to_sets()`.
- Function-local points-to computation:
  - `compute_points_to_sets()` initializes state with `init_alias_vars()`, builds constraints via `intra_build_constraints()`, and solves them with `solve_constraints()`.
  - After solving, it materializes:
    - `cfun->gimple_df->escaped`
    - `cfun->gimple_df->escaped_return`
    - per-pointer SSA-name solutions through `find_what_p_points_to()`
    - per-call use/clobber sets, refined by `determine_global_memory_access()` and by any call-specific varinfos such as `lookup_call_use_vi()` / `lookup_call_clobber_vi()`.
- Query helpers:
  - `first_vi_for_offset()` walks a field-linked varinfo chain and returns the field overlapping a bit offset, or `NULL` if the offset is outside the object.
  - `first_or_preceding_vi_for_offset()` returns the overlapping field when possible, otherwise the immediately preceding field, which supports coarser field-sensitive lookups.
  - `determine_global_memory_access()` intersects modref summary information and function-spec attributes to refine whether a call reads, writes, or uses global memory.
- IPA execution path:
  - `ipa_pta_execute()` switches `in_ipa_mode` on, initializes solver state, emits optional dumps, builds interprocedural constraints via `ipa_build_constraints()`, and solves them.
  - It then post-processes solutions to assign `shadow_var_uid` values for locals that may flow through recursion, computes `ipa_escaped_pt`, and walks every defined function in the current partition to assign SSA-name points-to sets plus direct/indirect call use/clobber summaries.
  - Between functions it clears `final_solutions` because what counts as "global" depends on the current function context.
  - Finally it releases all solver state with `delete_points_to_sets()` and resets `in_ipa_mode`.
- Pass wiring:
  - `pass_build_alias` and `pass_build_ealias` are dummy GIMPLE passes whose `TODO_rebuild_alias` completion step triggers alias rebuilding when `flag_tree_pta` is enabled.
  - `pass_ipa_pta` is a `simple_ipa_opt_pass` gated by `optimize`, `flag_ipa_pta`, and absence of front-end errors, and its `execute()` method calls `ipa_pta_execute()`.

## Dependencies

- GCC IR and pass infrastructure:
  - `tree.h`, `gimple.h`, `ssa.h`, `tree-ssa.h`, `tree-cfg.h`, `tree-dfa.h`, `tree-pass.h`
- Alias and constraint-building infrastructure:
  - `tree-ssa-structalias.h`
  - `pta-andersen.h`
  - `gimple-ssa-pta-constraints.h`
- Call graph and mod/ref infrastructure:
  - `cgraph.h`
  - `ipa-modref-tree.h`
  - `ipa-modref.h`
  - `attr-fnspec.h`
- Additional dependencies include statement walking, pretty-printing, layout, attributes, and string/varasm support used during constraint creation and diagnostics.

## Integration Points

- Feeds GCC's alias pipeline through `compute_may_aliases()`, which computes `cfun->gimple_df` points-to, escaped, call-use, and call-clobber data consumed by later optimization passes.
- Relies on separate constraint builders and solvers (`intra_build_constraints`, `ipa_build_constraints`, `solve_constraints`) rather than implementing graph construction locally, making this file the orchestration layer for PTA rather than the entire algorithm.
- Integrates with mod/ref summaries and function specs in `determine_global_memory_access()`, allowing call-side memory behavior to become more precise than a raw points-to solution alone.
- Connects IPA results back to function-local IR by annotating SSA names and call sites in every function body of the current partition.
- The alias and ealias pass objects integrate through `TODO_rebuild_alias`, which is how GCC schedules actual alias recomputation after earlier transformations.

## Risks

- The analysis is heavily stateful and global. Incorrect initialization or teardown ordering around `varmap`, `constraints`, `final_solutions`, or bitmap obstacks would corrupt later alias queries.
- Precision and soundness depend on correct representative handling in `var_rep` and on exact field-offset navigation. Any bug in `first_vi_for_offset()` style traversal can poison field-sensitive results across the solver.
- The file combines several information sources for call effects: constraint solutions, modref summaries, `attr_fnspec`, and direct/indirect call classification. Divergence among these sources can create subtle over- or under-approximation bugs.
- IPA mode has extra complexity around partitions, recursion, and shadow variables. Mishandling `in_other_partition`, `clone_of`, or `shadow_var_uid` would produce partition-sensitive regressions that are hard to reproduce.
- The header comments acknowledge conservatism and TODOs around globals, offsets into pointed-to structs, arrays, unions, and WHOPR/LTRANS interactions, so some imprecision is intentional and easy to regress accidentally.

## Test/Build Signals

- The implementation has strong dump support:
  - `dump_sa_stats`
  - `dump_sa_points_to_info`
  - `dump_alias_info`
  - optional symbol-table and constraint dumps in IPA mode
- Defensive checks are present through `gcc_assert`, including `compute_may_aliases()` asserting that no SSA update is needed after alias computation.
- Pass-gate signals:
  - `pass_build_alias` and `pass_build_ealias` require `flag_tree_pta`
  - `pass_ipa_pta` requires `optimize`, `flag_ipa_pta`, and `!seen_error()`
- Runtime/build success is also visible through solver-produced statistics in `stats`, proper population of `cfun->gimple_df` alias fields, and absence of verifier failures in downstream SSA/alias consumers.
