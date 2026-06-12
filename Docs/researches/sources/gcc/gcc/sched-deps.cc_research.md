# Research: sources/gcc/gcc/sched-deps.cc

## Purpose
This file is GCC’s core RTL instruction-scheduling dependency analyzer. It builds and manages dependence graphs for the Haifa/selective schedulers, covering register, memory, control, speculation, predication, scheduling groups, register-pressure metadata, and dependency-list lifecycle for instruction regions.

## Important APIs/Data Structures
- Global scheduler-facing state:
  - `sched_deps_info`
  - `h_d_i_d`
  - pending regsets such as `reg_pending_sets`, `reg_pending_clobbers`, `reg_pending_uses`, `reg_pending_control_uses`
  - dependency caches: `true_dependency_cache`, `output_dependency_cache`, `anti_dependency_cache`, `control_dependency_cache`, `spec_dependency_cache`
- Dependence representation and helpers:
  - `ds_to_dk`, `dk_to_ds`, `ds_to_dt`
  - `init_dep_1`, `init_dep`, `copy_dep`
  - `dump_dep`, `sd_debug_dep`, `dump_ds`, `debug_ds`
  - speculative status helpers `get_dep_weak`, `set_dep_weak`, `ds_merge`, `ds_full_merge`, `ds_max_merge`, `ds_weak`
- Dependency-list/node management:
  - `create_dep_node`, `delete_dep_node`
  - `create_deps_list`, `free_deps_list`, `clear_deps_list`
  - `sd_add_dep`, `sd_add_or_update_dep`, `sd_resolve_dep`, `sd_unresolve_dep`, `sd_copy_back_deps`, `sd_delete_dep`
  - `deps_pools_are_empty_p`
- Main analysis entrypoints:
  - `init_deps_global`, `finish_deps_global`
  - `init_deps`, `init_deps_reg_last`, `free_deps`
  - `sched_analyze`
  - `deps_analyze_insn`
  - `sched_free_deps`
  - `sched_deps_init`, `sched_deps_finish`, `extend_dependency_caches`
- Major analysis internals:
  - `flush_pending_lists`
  - `sched_analyze_1` for writes/clobbers
  - `sched_analyze_2` for reads/traversal
  - `sched_analyze_insn`
  - `sched_insns_conditions_mutex_p`
  - `sched_insn_is_legitimate_for_speculation_p`
  - `find_modifiable_mems`
- Key internal data structures referenced through headers:
  - `dep_t`, `dep_node_t`, `dep_link_t`, `deps_list_t`
  - `deps_desc`
  - `deps_reg`
  - `reg_use_data`, `reg_set_data`, `reg_pressure_data`

## Control Flow
1. `init_deps_global` allocates temporary regsets and wires Haifa hook callbacks into `sched_deps_info`.
2. `init_deps` initializes a `deps_desc` context with pending read/write/jump lists, per-register last-use/set/clobber chains, and post-call/barrier state.
3. `sched_analyze` walks instructions from `head` to `tail`, initializes per-insn dependency containers with `sd_init_insn`, and calls `deps_analyze_insn`.
4. `deps_analyze_insn` classifies jumps, calls, nonjump RTL, and debug insns, then dispatches into `sched_analyze_insn`.
5. `sched_analyze_insn` recursively traverses RTL patterns through `sched_analyze_1` and `sched_analyze_2`, collecting register uses/defs, memory aliasing edges, barriers, call effects, control dependencies, speculative-dependence metadata, and register-pressure annotations.
6. New edges are materialized through `note_dep`/`note_mem_dep`, then `sd_add_dep` or `sd_add_or_update_dep`; dependency caches may short-circuit duplicate lookups.
7. Special cases adjust graph shape for sched groups, predication, speculative checks, modifiable memory/increment pairs, prologue/epilogue ordering, and debug insns.
8. After scheduling, `sched_free_deps` tears down forward and backward lists and returns dep nodes/lists to pools; `free_deps` releases context lists; `finish_deps_global` frees transient regsets.

## Dependencies
- Includes a wide scheduler/backend surface: `rtl.h`, `df.h`, `ira*.h`, `insn-attr.h`, `sched-int.h`, `cselib.h`, `function-abi.h`, plus target hooks from `backend.h` and `target.h`.
- Depends heavily on dataflow (`df_*`), alias/dependence predicates such as `true_dependence`, `anti_dependence`, `output_dependence`, and RTL traversal helpers.
- Integrates with selective scheduling, speculative scheduling, and predication through flags in `current_sched_info`, `spec_info`, and target scheduler hooks.
- Uses object pools (`object_allocator`) for dependency nodes/lists and bitmap caches for duplicate-edge suppression in very large blocks.

## Integration Points
- Acts as the dependency backend for higher-level scheduling passes such as EBB/region scheduling in `sched-ebb.cc`.
- Exposes graph-management APIs consumed by the scheduler core through `sched-int.h`.
- Supplies register-pressure side metadata used by pressure-sensitive scheduling heuristics.
- Hooks into target-specific scheduler behavior through `sched_deps_info` callbacks and `targetm.sched.*`.
- Its speculation and predication semantics shape what transformations later scheduling stages are allowed to perform.

## Risks
- This file encodes many subtle invariants: dependence type/status consistency, pending-list flushing thresholds, call/barrier semantics, and debug-insn special handling. Small edits can create silent miscompilations rather than obvious crashes.
- Correctness relies on cross-subsystem contracts with DF, RTL alias analysis, target hooks, selective scheduling, and cselib; drift in any of those layers can invalidate dependency decisions.
- The code is performance-sensitive. The caches, list-length thresholds, lazy freeing, and pool allocators exist to control compile-time blowups on large functions.
- Speculative and predicated dependence merging is especially fragile because type bits, weakness values, and resolved/unresolved list placement all interact.
- Memory-dependence rewriting in `find_modifiable_mems` changes address expressions conditionally and therefore carries both correctness and target-profitability risk.

## Test/Build Signals
- No dedicated selftests are embedded here; validation mainly comes from GCC’s scheduler regression tests and broad compile/bootstrap coverage.
- Numerous `gcc_assert`, `gcc_checking_assert`, and `flag_checking` validations provide strong checking-build signals for malformed dependency graphs.
- The file’s centrality means GCC bootstrap, scheduler dumps, and target-specific instruction-scheduling tests are the practical build/test signals.
