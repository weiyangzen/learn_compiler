# Research: sources/gcc/gcc/ira-costs.cc

## Purpose
`ira-costs.cc` computes IRA's class, hard-register, and memory cost model for either allocnos or raw pseudos. It is the stage that turns RTL usage patterns, machine constraints, loop structure, and reload/LRA assumptions into the per-allocno `class_cost`, `memory_cost`, optional hard-reg cost vectors, and preferred classes that later drive coloring and spill decisions.

## Important APIs/data structures
- `struct costs`: compact variable-length record holding one memory cost plus per-cost-class register costs.
- `struct cost_classes`: per-pseudo description of which register classes should be costed, including class-to-index and hard-reg-to-index maps.
- `costs`, `total_allocno_costs`, `pref`, `regno_aclass`, `regno_equiv_gains`: main temporary arrays used while scoring pseudos/allocnos.
- `ira_init_costs_once()`, `ira_init_costs()`, `ira_costs()`, `ira_set_pseudo_classes()`, `ira_tune_allocno_costs()`: public entry points declared in `ira-int.h`.
- `find_costs_and_classes()`: main analysis driver that scans insns, accumulates class costs, and picks best/preferred classes.
- `setup_allocno_class_and_costs()`: materializes chosen classes and hard-reg cost vectors onto allocnos.
- `calculate_equiv_gains()`: LRA/reload-oriented adjustment that scores whether pseudo equivalences are worth using.
- `target_ira_int::{x_init_cost,x_temp_costs,x_op_costs,x_this_op_costs}`: target-owned scratch storage reused across IRA invocations.

## Control flow
- `ira_init_costs_once()` null-initializes target-global scratch pointers once per compiler lifetime.
- `ira_init_costs()` allocates target scratch buffers sized for the current target's `ira_important_classes_num`.
- `ira_costs()` is the allocno path:
  1. sets `allocno_p = true`;
  2. allocates temporary cost state with `init_costs()`;
  3. creates `total_allocno_costs` and per-regno cost-class metadata;
  4. optionally runs `calculate_elim_costs_all_insns()` for old reload;
  5. runs `find_costs_and_classes()`;
  6. calls `setup_allocno_class_and_costs()`;
  7. frees temporary class/cost state.
- `ira_set_pseudo_classes()` is the pseudo-only path used to precompute preferred classes without mutating allocnos. It shares the same `find_costs_and_classes()` engine and optionally flips `pseudo_classes_defined_p`.
- `find_costs_and_classes()` performs one or two passes. On the first pass it builds cost-class sets from mode or tentative preferred class, scans instructions via `process_bb_for_costs()` or `process_bb_node_for_costs()`, and accumulates costs. On the expensive-optimization second pass it reuses the first-pass best classes to narrow the class search.
- During allocno mode, `ira_traverse_loop_tree(..., process_bb_node_for_costs, NULL)` lets nested regions contribute to `costs`, after which results are copied into `total_allocno_costs`.
- `calculate_equiv_gains()` walks equivalence init insns and normal insns to reward or penalize replacing a pseudo with invariant/memory/constant equivalents.
- `setup_allocno_class_and_costs()` copies final memory/class decisions into each allocno and, when preferred class and chosen allocno class differ, lazily expands per-hard-reg cost vectors from the temporary class costs. It then traverses the loop tree again to account for hard-reg move costs across region boundaries.
- `ira_tune_allocno_costs()` is a post-live-range refinement step. It raises hard-reg costs for call-crossing allocnos that would need caller-save traffic and adds a frequency-based bias against unaligned multi-register placements.

## Dependencies
- Core GCC RTL and target infrastructure: `rtl.h`, `target.h`, `tm_p.h`, `insn-config.h`, `reload.h`, `addresses.h`, `print-rtl.h`.
- IRA shared state from `ira.h` and `ira-int.h`, especially allocno metadata, loop-tree traversal, cost-vector helpers, move-cost tables, and caller-save helpers.
- Register-class and hard-reg tables such as `ira_class_hard_regs_num`, `ira_class_hard_regs`, `ira_pressure_class_translate`, `ira_register_move_cost`, and `ira_memory_move_cost`.
- Dataflow from the current function CFG via `ira_traverse_loop_tree`, `FOR_EACH_BB_FN`, and block frequencies.
- Reload/LRA-specific state such as `ira_use_lra_p`, `ira_reg_equiv`, and `calculate_elim_costs_all_insns()`.

## Integration points
- Produces the `ALLOCNO_CLASS`, `ALLOCNO_MEMORY_COST`, `ALLOCNO_CLASS_COST`, `ALLOCNO_HARD_REG_COSTS`, and `ALLOCNO_CONFLICT_HARD_REG_COSTS` inputs used later by IRA coloring and spill heuristics.
- Consumes pseudo-class hints from `ira_set_pseudo_classes()` to make later allocno costing narrower and cheaper.
- Depends on loop-tree mappings (`ira_curr_regno_allocno_map`, `ALLOCNO_LOOP_TREE_NODE`) built by earlier IRA construction passes.
- Feeds downstream decisions in `ira-color.cc` and related assignment logic through the allocno fields it populates.
- Uses live-range/call-crossing facts produced later by `ira_create_allocno_live_ranges()` when `ira_tune_allocno_costs()` adjusts caller-save-sensitive costs.

## Risks
- The file is heavily target-sensitive: incorrect class filtering, move-cost initialization, or prohibited-register handling can silently bias allocation quality or generate invalid hard-reg preferences.
- `find_costs_and_classes()` has dual modes for pseudos vs allocnos and dual behavior for LRA vs old reload; changes that are correct in one mode can regress the other.
- The variable-sized `struct costs` storage depends on consistent `struct_costs_size` bookkeeping and class-count calculations.
- The second costing pass under `flag_expensive_optimizations` narrows the class universe; bad first-pass class choices can reinforce themselves.
- `ira_tune_allocno_costs()` mixes frequency, caller-save, and alignment biases; over-adjustment can worsen spill quality or distort target-specific intent.

## Test/build signals
- No local tests are defined in this file; validation is by successful GCC build and register-allocation correctness/performance across the testsuite.
- Useful signals after modifications are:
  - IRA dump changes from `-fira-verbose` showing class/cost selection differences.
  - Reload/LRA behavior changes on targets with strong register-class asymmetry.
  - Regressions in call-heavy code, invariant-equivalence handling, or multi-register allocations.
  - Compile-time failures around `target_ira_int::free_ira_costs()` and any code touching `ira_register_move_cost` initialization.
