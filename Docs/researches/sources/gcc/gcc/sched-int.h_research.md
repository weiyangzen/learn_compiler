# Research: sources/gcc/gcc/sched-int.h

## Purpose
This header is the internal contract for GCC's RTL instruction schedulers when `INSN_SCHEDULING` is enabled. It centralizes scheduler-wide enums, shared globals, dependency graph types, ready-list state, region metadata, and the cross-file function declarations that tie together Haifa scheduling, region scheduling, EBB scheduling, dependence analysis, and selective scheduling.

## Important APIs/Data Structures
- `enum sched_pass_id_t` identifies which scheduler frontend is active: region, EBB, SMS, or selective scheduling.
- `enum sched_pressure_algorithm` records the register-pressure strategy in use.
- `common_sched_info_def` is the main shared callback table. Its hooks let a scheduler repair CFG after jump motion, add blocks, estimate block size, assign LUID behavior to non-insns, and expose the active pass ID.
- LUID support is exposed through `sched_luids`, `sched_max_luid`, `INSN_LUID`, `LUID_BY_UID`, `SET_INSN_LUID`, and initialization/finalization helpers. This is the per-insn numbering substrate used by other scheduler data structures.
- `ready_list` models the issue-ready queue with raw storage (`vec`), capacity (`veclen`), ordering state (`first`), ready count, and debug-insn count.
- Dependency modeling starts with `dep_replacement`, then `_dep`, which stores producer/consumer insns, speculative-rewrite metadata, encoded dependence status, legacy dependence type, and cached cost. Accessor macros like `DEP_PRO`, `DEP_CON`, `DEP_STATUS`, and `DEP_REPLACE` are used as the stable interface.
- The dependency graph is extended through `_dep_link` and `_deps_list`, which represent intrusive list nodes and adjacency lists for dependence walks.
- `region` defines the unit of interblock scheduling: number of blocks, offset into `rgn_bb_table`, a "dependencies already computed" bit, and a "has real EBB" bit.
- Region mapping globals `rgn_table`, `rgn_bb_table`, `block_to_bb`, `containing_rgn`, and `ebb_head` provide the translation layer between CFG block numbers, region-local topological order, and EBB boundaries.

## Control Flow
The file itself contains almost no executable control flow; its role is to impose a lifecycle and layering on the surrounding scheduler implementation.

The declared API suggests the normal region-scheduler sequence:
- initialize scheduler-global state with `sched_init`, `sched_init_bbs`, LUID setup, and target extension hooks;
- initialize region scheduling with `sched_rgn_init`, `rgn_setup_region`, `sched_rgn_compute_dependencies`, and `sched_rgn_local_init`;
- compute priorities and manage the ready list through `compute_priorities`, `sched_extend_ready_list`, `try_ready`, `get_ready_element`, `number_in_ready`, and `max_issue`;
- schedule either regions or EBBs through `schedule_ebb` and the region APIs;
- finish with ready-list teardown, local/region cleanup, and `sched_finish`.

The selective-scheduling branch is explicitly visible through `sel_sched_p()`, `sel_find_rgns`, `sel_mark_hard_insn`, `sel_add_to_insn_priority`, and `sel_insn_is_speculation_check`, showing that this header is used as the compatibility surface between Haifa-style and selective schedulers.

## Dependencies
- The header depends on GCC RTL/CFG core types already being visible, including `basic_block`, `edge`, `rtx`, `rtx_insn`, `state_t`, `regset`, `bitmap`, and `HARD_REG_SET`.
- It depends heavily on GCC vector containers via `vec<T>`.
- Many declarations point to implementations in other scheduler translation units: `haifa-sched.cc`, `sel-sched-ir.cc`, `sched-rgn.cc`, `sched-ebb.cc`, and scheduler dependence code.
- It assumes target and DFA scheduling support through `dfa_state_size`, `advance_state`, and `curr_state`.

## Integration Points
- `common_sched_info` is the main runtime integration point; every scheduler pass installs a pass-specific callback table behind this pointer.
- Region scheduling integrates through the exported region globals and helpers such as `sched_rgn_init`, `rgn_setup_region`, `sched_rgn_compute_dependencies`, `extend_regions`, and `rgn_make_new_region_out_of_new_block`.
- Dependence analysis integrates through the `dep_*` structures, the `sd_*` APIs, and the `FOR_EACH_DEP` iterator macro.
- Selective scheduling integrates through pass detection (`sel_sched_p`) and selective-only hooks, while still sharing the same LUID, dependence, ready-list, and dump infrastructure.
- Dumping and diagnostics are wired through `setup_sched_dump`, region debug/dot dump APIs, and the ready/dependence debug helpers.

## Risks
- This header exposes a large mutable global surface. Correctness depends on many globals (`common_sched_info`, region tables, LUID vectors, ready state, current DFA state) being initialized and torn down in the right order.
- The dependency representation is compact and bitfield-heavy. Changes to `_dep.cost` require updating `UNKNOWN_DEP_COST`, which is a maintenance hazard called out in the comments.
- The region/block translation macros assume all mapping arrays are current and sized correctly; stale mappings would silently corrupt scheduling decisions.
- Selective scheduling and Haifa scheduling share this interface but do not use identical semantics, which raises the risk of mode-specific invariants being broken when common declarations evolve.

## Test/Build Signals
- The entire header is gated by `#ifdef INSN_SCHEDULING`, so builds without scheduler support exclude this API surface completely.
- Multiple comments and fields show assertion-oriented validation, especially `sched_pass_id` being used in assertions and the explicit pass-ID checks in `sel_sched_p()`.
- The exported debug APIs (`sd_debug_dep`, region/dependence dump routines) indicate that scheduler bring-up relies heavily on internal diagnostics rather than standalone unit tests.
- The presence of pass-construction and lifecycle APIs in this header is a build signal that these declarations are consumed by multiple RTL scheduler passes and must remain cross-file ABI-stable inside the GCC source tree.
