# Research: sources/gcc/gcc/ira-lives.cc

## Purpose
`ira-lives.cc` computes allocno live ranges, hard-register conflicts, call-crossing metadata, and register-pressure summaries from RTL dataflow. It is the liveness bridge between IRA's region/allocno model and the later conflict/coloring stages.

## Important APIs/data structures
- Global live-range state: `ira_max_point`, `ira_start_point_ranges`, `ira_finish_point_ranges`.
- Scan-time state: `curr_point`, `objects_live`, `allocnos_processed`, `hard_regs_live`, `curr_bb_node`, `last_call_num`, `allocno_saved_at_call`, `preferred_alternatives`, `ignore_reg_for_conflicts`, and `curr_reg_pressure`.
- Pressure tracking: `high_pressure_start_point[N_REG_CLASSES]` and per-loop-node `reg_pressure`.
- Public entry points:
  - `ira_create_allocno_live_ranges()`
  - `ira_compress_allocno_live_ranges()`
  - `ira_rebuild_start_finish_chains()`
  - `ira_finish_allocno_live_ranges()`
  - `ira_print_live_range_list()` and debug helpers
  - `ira_implicitly_set_insn_hard_regs()`
- Core walkers/helpers:
  - `process_bb_node_lives()`
  - `make_object_live()` / `make_object_dead()`
  - `make_hard_regno_live()` / `make_hard_regno_dead()`
  - `inc_register_pressure()` / `dec_register_pressure()`
  - `process_single_reg_class_operands()`
  - `process_register_constraint_filters()`
  - `find_call_crossed_cheap_reg()`
  - `create_start_finish_chains()`
  - `remove_some_program_points_and_update_live_ranges()`

## Control flow
- `ira_create_allocno_live_ranges()` initializes sparse sets and per-allocno call-save bookkeeping, resets `curr_point`, then traverses the IRA loop tree with `process_bb_node_lives()` as the BB callback.
- `process_bb_node_lives()` is the main reverse RTL scan for each basic block:
  1. initialize current pressure from `df_get_live_out(bb)` and existing live hard regs;
  2. mark live-out pseudos via `mark_pseudo_regno_live()`;
  3. process EH-specific out-of-region conflicts if needed;
  4. walk nondebug insns in reverse;
  5. mark defs live first, handle parallel-output/use overlap cases, derive preferred alternatives and register filters, and process hard single-register operand constraints;
  6. on calls, record call-crossing facts, ABI clobber sets, cheap-call exceptions, and EH landing-pad conflicts;
  7. mark defs dead, early-clobber/input conflicts, then advance `curr_point`;
  8. mark uses live, handle input-side operand constraints and hard-reg early clobbers, then advance `curr_point` again;
  9. after the block, account for abnormal/EH predecessor restrictions and close all still-live objects.
- `make_object_live()` starts a new live range if the current point is not adjacent to the last open range.
- `make_object_dead()` finalizes the current range, merges current live hard-reg conflicts into the object, preserves the special non-conflicting copy source when appropriate, and updates excess-pressure length.
- Pressure helpers increment/decrement all relevant superclasses of an allocno pressure class, track maxima on the current loop node, and count intervals where pressure exceeds available hard regs.
- After all blocks are scanned, `ira_create_allocno_live_ranges()` sets `ira_max_point = curr_point` and builds `ira_start_point_ranges`/`ira_finish_point_ranges` with `create_start_finish_chains()`.
- `ira_compress_allocno_live_ranges()` removes inert program points by computing a compact map from born/dead events, rewriting every live range, merging adjacent ranges, and rebuilding the start/finish chains.
- `ira_rebuild_start_finish_chains()` is the public rebuild hook used when later passes, such as emit, add new ranges and program points.

## Dependencies
- GCC RTL/dataflow infrastructure: `df.h`, `rtl.h`, `stmt.h`, `except.h`, `predict.h`.
- Target and ABI information: `target.h`, `tm_p.h`, `function-abi.h`, `insn-config.h`.
- IRA shared definitions from `ira.h` and `ira-int.h`, including allocnos, objects, loop tree, cost helpers, and debug support.
- `sparseset.h` for efficient tracking of currently-live objects and processed allocnos.
- CFG liveness and EH queries such as `df_get_live_in/out`, `bb_has_abnormal_pred`, `has_abnormal_call_or_eh_pred_edge_p`, and `get_eh_region_from_rtx`.

## Integration points
- Produces `OBJECT_LIVE_RANGES`, `OBJECT_CONFLICT_HARD_REGS`, `OBJECT_TOTAL_CONFLICT_HARD_REGS`, `ALLOCNO_CALL_FREQ`, `ALLOCNO_CALLS_CROSSED_NUM`, `ALLOCNO_CHEAP_CALLS_CROSSED_NUM`, and per-loop `reg_pressure`, all of which are consumed later by conflict building, coloring, and cost tuning.
- `ira_tune_allocno_costs()` in `ira-costs.cc` relies on the call-crossing and hard-reg conflict facts built here.
- `ira-emit.cc` adds extra ranges/copies after inserting moves and then relies on `ira_rebuild_start_finish_chains()` semantics defined here.
- Single-register operand processing and register-filter capture connect machine description constraints to IRA's conflict and class-selection logic.
- EH and abnormal-edge handling ensures the allocator respects ABI clobbers and special CFG edges before assignment happens.

## Risks
- Reverse-scan liveness logic is correctness-critical. Ordering changes between defs, uses, calls, and early clobbers can create silent conflict omissions or false conflicts.
- Call handling is subtle: cheap-call reconstruction, caller-save accounting, EH landing-pad conflicts, and abnormal-edge restrictions all interact.
- Program-point compression mutates every live range and merges neighbors; off-by-one mistakes there can invalidate conflict analysis globally.
- The file mixes allocno pressure accounting with conflict construction. A bug may show up as poor allocation quality rather than immediate wrong-code, making regressions harder to localize.
- The non-conflicting register-copy exception is LRA-sensitive and intentionally narrow; broadening it incorrectly risks overlapping pseudo assignments.

## Test/build signals
- There are no direct unit tests here; the main validation signals are successful GCC bootstrap and testsuite runs that stress register allocation, EH, abnormal edges, and call-heavy code.
- High-value regression indicators include:
  - changed IRA verbose live-range dumps;
  - unexpected caller-save behavior or stack-register usage on abnormal edges;
  - failures in EH or `setjmp`-related tests;
  - increased spill/reload noise after live-range compression changes.
- Build failures are less likely than semantic regressions because most mistakes here preserve signatures but alter liveness facts.
