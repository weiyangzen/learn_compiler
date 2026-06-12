# Research: sources/gcc/gcc/ira.cc

## Purpose
`ira.cc` is the top-level coordination unit for GCC's Integrated Register Allocator (IRA). It initializes target-specific register-allocation metadata, drives the main IRA pass over RTL, bridges IRA with reload or LRA, and owns shared allocator state that other IRA implementation files consume. The long file header also serves as the architectural overview for IRA's regional graph-coloring strategy, including allocnos, caps, copies, live ranges, and the split between build/color/emit/flatten/reassign phases.

## Important APIs/Data Structures
- `struct target_ira default_target_ira` and `class target_ira_int default_target_ira_int`: process-wide and target-switchable storage for IRA target tables.
- Global state such as `ira_dump_file`, `ira_spilled_reg_stack_slots`, `ira_overall_cost`, `ira_reg_cost`, `ira_mem_cost`, `ira_load_cost`, `ira_store_cost`, `ira_shuffle_cost`, `ira_move_loops_num`, `ira_additional_jumps_num`, `ira_use_lra_p`, `ira_conflicts_p`, and `ira_in_progress`.
- Initialization helpers:
  - `setup_reg_mode_hard_regset()`
  - `setup_class_hard_regs()`
  - `setup_class_subset_and_memory_move_costs()`
  - `setup_reg_class_nregs()`
  - `setup_prohibited_and_exclude_class_mode_regs()`
  - `find_reg_classes()`
  - `setup_hard_regno_aclass()`
- Public entrypoints defined here and exposed via `ira.h`:
  - `ira_init_once()`
  - `ira_init()`
  - `ira_init_register_move_cost(machine_mode)`
  - `ira_setup_eliminable_regset()`
  - `ira_bad_reload_regno(int, rtx, rtx)`
  - `ira_update_equiv_info_by_shuffle_insn(...)`
  - `ira_expand_reg_equiv()`
  - scratch-handling APIs such as `ira_former_scratch_p`, `ira_remove_insn_scratches`, `ira_restore_scratches`, `ira_nullify_asm_goto`
- GCC pass registration:
  - `pass_data_ira`, `class pass_ira`, `make_pass_ira(...)`
  - `pass_data_reload`, `class pass_reload`, `make_pass_reload(...)`

## Control Flow
`ira_init_once()` runs once per compiler lifetime, initializing cost infrastructure and querying `targetm.lra_p()` to decide whether the current target uses LRA. `ira_init()` runs whenever register-related target state changes and rebuilds mode/class/register tables used by later allocation.

The main allocator body is `static void ira(FILE *f)`. It begins by counting hard-register references, optionally preparing critical-edge placeholders for jump output reloads when using LRA, setting dump verbosity, initializing PIC and DF state, and deciding whether to simplify allocation for very large functions. It then initializes caller-save support, prohibited move tables, liveness/dataflow, equivalence tracking, alias/loop state, and pseudo-class metadata before calling the main subsystem phases:
- `ira_build()` constructs the IRA IR.
- `ira_color()` performs regional coloring and spill decisions.
- `ira_initiate_emit_data()` plus `ira_emit(loops_p)` materialize code changes.
- If loops/regional allocation were involved, either `ira_flattening(...)` or LRA-specific remapping runs, followed by possible reassignment preparation.
- Final bookkeeping computes renumbering, allocation cost, spill slot state, and moveable-pseudo cleanup.

`do_reload()` is the post-IRA continuation. It dispatches either to `lra(...)` or classic `reload(...)`, then tears down IRA state, rebuilds DF/liveness information, reruns optional DCE, restores PIC pseudo state, and emits late diagnostics such as frame-pointer reservation errors and generic stack-check warnings.

At pass-manager level, `pass_ira::execute` toggles `ira_in_progress`, calls `ira(dump_file)`, and returns control to GCC's RTL pipeline. `pass_reload::execute` then runs `do_reload()`.

## Dependencies
- Core GCC backend infrastructure: `config.h`, `system.h`, `coretypes.h`, `backend.h`, `target.h`, `rtl.h`, `tree.h`.
- Dataflow and CFG machinery: `df.h`, `cfgrtl.h`, `cfgbuild.h`, `cfgcleanup.h`, `cfgloop.h`, `dce.h`, `shrink-wrap.h`.
- IRA/LRA internals: `ira.h`, `ira-int.h`, `lra.h`, `reload.h`.
- Target hooks and register metadata: `tm_p.h`, `insn-config.h`, `regs.h`.
- Pass and diagnostics support: `tree-pass.h`, `diagnostic-core.h`, `output.h`, `print-rtl.h`.
- Many substantive algorithms are delegated to sibling files named in the header comment, especially `ira-build.cc`, `ira-color.cc`, `ira-costs.cc`, `ira-lives.cc`, `ira-conflicts.cc`, and `ira-emit.cc`.

## Integration Points
- Exposes IRA lifecycle APIs consumed by the rest of the compiler through `ira.h`.
- Uses `targetm` hooks for register-mode legality, move costs, PIC setup, frame-pointer requirements, and LRA selection.
- Cooperates tightly with DF: it adds/removes problems, calls `df_analyze()`, rescans instructions after reload, and relies on DF use/def chains.
- Coordinates with loop and dominance infrastructure before and after regional allocation.
- Hands off to LRA or classic reload depending on `ira_use_lra_p`, and preserves state that reload/LRA later query, such as spill slot and equivalence information.
- Registers the `"ira"` and `"reload"` RTL passes so the file is the pass-manager integration point for register allocation.

## Risks
- This file owns a large amount of mutable global state; ordering bugs between initialization, IR build, emit, flattening, and reload cleanup can create latent allocator failures.
- Behavior diverges significantly between LRA and classic reload paths, so fixes in one branch can easily miss the other.
- Simplified LRA mode for very large functions disables conflicts and regional allocation features; research or debugging based on optimized paths may not generalize.
- Many heuristics depend on target hooks and register-class tables built here. Incorrect target metadata can produce systemic misallocation rather than local failures.
- The file mixes pass orchestration, target-table setup, equivalence handling, scratch rewriting, and reload transition logic, making regressions hard to isolate.

## Test/Build Signals
- Successful compilation requires this file to satisfy pass registration symbols `make_pass_ira` and `make_pass_reload`.
- `gcc_checking_assert`, `ira_assert`, and optional `ENABLE_IRA_CHECKING` paths provide strong debug-build signals for invalid allocation state.
- The file emits allocator diagnostics and dump traces via `ira_dump_file` and `flag_ira_verbose`, which are the main runtime observability mechanisms.
- Correct interaction with DF rebuilds, `cleanup_cfg`, `run_fast_dce`, and loop teardown is an important post-allocation health signal; failures often surface as RTL verification or later reload/LRA issues rather than local compile errors.
