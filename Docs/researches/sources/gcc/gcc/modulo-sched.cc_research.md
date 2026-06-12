# Research: sources/gcc/gcc/modulo-sched.cc

## Purpose
This file implements GCC's Swing Modulo Scheduling (SMS) pass for RTL loops. It targets single-basic-block countable loops, builds a dependence graph, searches for a modulo schedule with initiation interval (`II`) near the theoretical minimum, and rewrites the loop into kernel/prolog/epilog form with register-move expansion when needed.

## Important APIs/Data Structures
- `struct partial_schedule`: central scheduling container with `ii`, `rows`, `rows_length`, `min_cycle`, `max_cycle`, `stage_count`, the owning DDG `g`, and any inserted register moves.
- `struct ps_insn`: one scheduled item, identified either as a DDG node or a synthetic register-move node, with absolute `cycle` and row links.
- `struct ps_reg_move_info`: metadata for modulo variable expansion, including defining node, use bitmap, original/new registers, consecutive-stage span, and generated move instruction.
- DDG/scheduler interfaces: `create_ddg`, `free_ddg`, `haifa_sched_init/finish`, `sched_deps_info`, `current_sched_info`, and DFA-based conflict checks drive scheduling legality.
- Core scheduling helpers: `sms_order_nodes`, `sms_schedule_by_order`, `get_sched_window`, `try_scheduling_node_in_cycle`, `schedule_reg_moves`, `permute_partial_schedule`, and `generate_prolog_epilog`.
- Pass wrapper: `pass_sms` / `make_pass_sms`, registered as RTL pass `sms`.

## Control Flow
The entry point is `sms_schedule()`, called from `pass_sms::execute()` after `cfg_layout_initialize`. The driver first initializes loop analysis and Haifa scheduler state, then scans loops to find candidates. A candidate must be canonical, single-full-basic-block, countable through `doloop_register_get`, above profile/count thresholds, and free of disallowed constructs like calls, barriers, prohibited hard-register uses, and most non-single-set instructions.

For each accepted loop, SMS builds a DDG with `create_ddg`. In the transformation phase it computes node order with `sms_order_nodes`, estimates recurrence/resource lower bounds with `rec_mii` and `res_MII`, and tries to construct a `partial_schedule` for increasing `II` values up to `maxii`. `sms_schedule_by_order()` repeatedly picks nodes in the chosen order, derives feasible scheduling windows from scheduled predecessors and successors, and places nodes only if resource and same-cycle ordering constraints pass conflict checks.

If a schedule is found, the pass normalizes or rotates it so the closing branch lands in row `ii - 1`, computes stage count, and rejects cases where the stage count is too small to matter or too large for known trip counts. It then assigns row/column order, inserts modulo-variable-expansion moves with `schedule_reg_moves`, and rewrites the loop body using `permute_partial_schedule`.

Finally, SMS adjusts the loop trip count in place when possible, otherwise versions the loop when runtime count checks are needed. It marks software-pipelined loops unschedulable for later passes when rescheduling is disabled, dirties DF info for the modified block, applies the inserted register moves, and generates prolog/epilog code with duplicated staged instructions. The pass then finalizes scheduler and loop-analysis state and restores CFG layout.

## Dependencies
- RTL scheduling infrastructure: `sched-int.h`, Haifa scheduler globals, DFA/resource conflict logic, and `insn-attr.h`.
- Loop analysis and transformation: `cfgloop.h`, `loop-unroll.h`, `loop_optimizer_init/finalize`, `loop_version`, `canon_loop`.
- Dependence graph support: `ddg.h`.
- Dataflow/register state: `df.h`, `regs.h`, `hard-reg-set.h`.
- CFG/layout manipulation: `cfgrtl.h`, `cfghooks.h`, `cfg_layout_initialize/finalize`.
- Profiling and debug controls: `profile.h`, `gcov-io.h`, `dbgcnt.h`.

## Integration Points
- Runs as RTL pass `sms` only when `optimize > 0` and `flag_modulo_sched` are both true.
- Reuses Haifa scheduler data structures rather than implementing a fully separate dependency engine, so changes in scheduler semantics or DFA models affect SMS behavior directly.
- Interacts with loop versioning and trip-count analysis to decide whether transformed kernels are profitable and legal.
- Produces RTL patterns that later scheduling passes may skip via `mark_loop_unsched`, making this pass part of a larger scheduling pipeline rather than a standalone transformation.

## Risks
- Applicability is intentionally narrow. Loops outside the single-BB do-loop shape are silently skipped, so coverage depends on earlier canonicalization quality.
- The algorithm is resource-model sensitive. Incorrect target DFA or scheduler dependency modeling can admit illegal schedules or reject profitable ones.
- Register-move expansion is complex: it introduces synthetic nodes and extra pseudos after scheduling. Mistakes here would corrupt live ranges across overlapping iterations.
- The pass rewrites loop structure, trip counts, and sometimes versions loops. Any mismatch between computed stage count and generated prolog/epilog structure can break semantics at loop boundaries.

## Test/Build Signals
- File is compiled only under `#ifdef INSN_SCHEDULING`.
- `pass_sms` requires runtime flags `-fmodulo-sched` style configuration (`flag_modulo_sched`) and returns `TODO_df_finish`, signaling that DF info must be rebuilt after RTL surgery.
- Extensive `dump_file` output reports candidate rejection reasons, DDG stats, MII values, scheduling success/failure, and final partial schedules; this is the primary internal validation path.
- Assertions around DDG creation, branch placement, stage-count calculations, and schedule verification indicate invariants that target regression tests should stress.
