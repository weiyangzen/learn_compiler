# Research: sources/gcc/gcc/sel-sched.cc

## Purpose
`sel-sched.cc` implements GCC's selective instruction scheduler and software pipeliner when `INSN_SCHEDULING` is enabled. It owns the concrete pass logic behind selective scheduling after region formation: global initialization, per-region scheduling, fence propagation, availability-set computation, code motion, bookkeeping-copy insertion, and optional loop pipelining/rescheduling cleanup.

## Important APIs/Data Structures
- Global pass entry points are `run_selective_scheduling()` and `maybe_skip_selective_scheduling()`, with region-local orchestration through `sel_sched_region`, `sel_sched_region_1`, and `sel_sched_region_2`.
- Scheduler state is driven by globals such as `pipelining_p`, `bookkeeping_p`, `max_insns_to_rename`, `fences`, `global_level`, `blocks_to_reschedule`, and statistics counters for bookkeeping, renaming, and substitution.
- `MOVEUP_EXPR_CODE` classifies how an expression survives motion analysis: unchanged, needs RHS scheduling, impossible to move, or transformed.
- `hard_regs_data` caches per-mode hard-register availability and rename candidates; `reg_rename` captures path-sensitive rename constraints and crossed call ABI information.
- `cmpd_local_params`, `moveop_static_params`, and `fur_static_params` carry mutable and immutable state across recursive code-motion traversals.
- `code_motion_path_driver_info_def` abstracts the common traversal used by both `move_op` and `find_used_regs`, swapping behavior via hook tables `move_op_hooks` and `fur_hooks`.
- Boundary and availability processing centers on `av_set_t`, `expr_t`, `fence_t`, `bnd_t`, and helper routines such as `compute_av_set`, `compute_av_set_on_boundaries`, `find_sequential_best_exprs`, `find_best_expr`, and `fill_insns`.

## Control Flow
- `run_selective_scheduling()` exits early for degenerate CFGs, otherwise performs `sel_global_init()`, schedules each region with `sel_sched_region(rgn)`, and tears down state with `sel_global_finish()`.
- `sel_sched_region()` initializes region-local data with `sel_region_init`, decides whether scheduling is enabled via debug counters and region flags, and either runs normal selective scheduling or a forced-next-insn mode used to preserve downstream bundling metadata.
- `sel_sched_region_1()` purges empty blocks, assigns sequence numbers, initializes the first fence set, and calls `sel_sched_region_2()`. When loop pipelining is active, it then disables pipelining/bookkeeping features and iteratively reschedules blocks marked in `blocks_to_reschedule`.
- `sel_sched_region_2()` is the main scheduling loop. While fences remain, it picks scheduling order, schedules on fences, calculates successor fences, and renumbers staged instructions.
- `fill_insns()` is the inner scheduling kernel for one fence. It computes boundary availability sets, filters impossible/debug/bookkeeping-sensitive expressions, repeatedly chooses a best expression, stalls cycles if required, schedules the chosen expression on a boundary, updates fence timing/state, and grows successor boundaries until the current group must end.
- `schedule_expr_on_boundary()` bridges selection and motion: it finds the sequential expression corresponding to a chosen VLIW-form expression, prepares CFG state for conditional branches, runs `move_exprs_to_boundary()`, and either moves or re-emits the instruction at the chosen insertion point.
- `move_exprs_to_boundary()` delegates real code motion to `move_op()`, which in turn uses the generic `code_motion_path_driver()` plus `move_op_hooks` to walk CFG paths, remove or copy original instructions, synthesize bookkeeping copies, and update liveness/availability metadata.
- Availability computation is bottom-up through `compute_av_set_inside_bb`, `compute_av_set_at_bb_end`, and `compute_av_set`; ranking and issue checks then happen in `fill_vec_av_set`, `fill_ready_list`, `choose_best_insn`, and `find_best_expr`.

## Dependencies
- Uses GCC backend and RTL infrastructure heavily: `rtl.h`, `df.h`, `regs.h`, `cfgbuild.h`, `cfgcleanup.h`, `target.h`, `sched-int.h`, `ira*.h`, and loop/regset support guarded by `INSN_SCHEDULING`.
- Depends on selective-scheduling-specific IR and diagnostics from `sel-sched-ir.h`, `sel-sched-dump.h`, and declarations from `sel-sched.h`.
- Relies on scheduler shared services such as DFA state transitions, issue-rate hooks, dependency contexts, region setup/teardown, dominance info, liveness sets, and target context hooks.
- Pipelining support depends on loop metadata and block rescheduling bitmaps.

## Integration Points
- Serves as the implementation behind the public declarations in `sel-sched.h`.
- Reuses generic scheduler initialization/finalization via `sched_rgn_init`, `sched_init`, `sched_deps_init`, `sched_finish`, and related helpers, so it plugs into GCC's broader scheduling framework rather than acting as an isolated pass.
- Coordinates with target hooks for issue ordering, cycle advancement, DFA state transitions, target-context preservation, and possibly bundling-sensitive metadata.
- Produces scheduling metadata consumed by later bundling and post-scheduling phases, including `INSN_SCHED_CYCLE`, readiness cycles, and region/fence sequencing.

## Risks
- The file explicitly notes that the full data dependence graph is not maintained during scheduling and compensates with multiple caches; stale or incomplete cache invalidation is a correctness risk.
- Code motion is path-sensitive and may insert bookkeeping copies or speculation checks; wrong dominance, liveness, or origin tracking can silently miscompile.
- Pipelining introduces additional CFG and loop-structure sensitivity, especially around back-edges, speculation, and post-pass rescheduling of generated code.
- The implementation is highly stateful, with many global variables and fence-local caches; cross-region leakage or missed resets would be hard to diagnose.
- Several comments document unsupported or partially supported cases, including limited jump movement behavior and multiple-jump/multiple-boundary constraints.

## Test/Build Signals
- Compiled only under `#ifdef INSN_SCHEDULING`, so build coverage depends on scheduler-enabled GCC configurations.
- Diagnostic counters (`dbg_cnt`) gate both pass execution and per-region scheduling, indicating this file is expected to participate in GCC's debugging/self-check workflows.
- Verbose tracing through `sched_verbose`, `sel_print`, `dump_*`, and state dumps provides primary runtime inspection signals for scheduler behavior.
- The absence of local selftests in this file means confidence comes from full compiler build/regression suites, target-specific scheduler tests, and any failures in downstream bundling or RTL verification.
