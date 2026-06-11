# Research: sources/binutils-gdb/sim/cris/cris-sim.h

Source group: `group-000604-2726ca384387`
Grouped report: `Docs/researches/groups/group-000604-2726ca384387_research.md`

## `sources/binutils-gdb/sim/cris/cris-sim.h`
Shared CRIS simulator support header. It collects profiling state, simulator hook prototypes, trace helpers, and default stubs/macros used by both v10 and v32 backends.

Important symbols and configuration:
- `CRIS_MISC_PROFILE` tracks branch behavior, per-category stall counts, total basic cycles, trace flags, and a 256-entry branch predictor table for v32 profiling.
- Profiling flag macros define output modes: `FLAG_CRIS_MISC_PROFILE_SIMPLE`, `..._UNALIGNED`, `..._SCHEDULABLE`, `..._ALL`, `..._XSIM_TRACE`.
- Declares external handlers for break instructions, decode-cache flushing, interrupt delivery, callback setup, and configurable behavior for unknown syscalls.
- `cris_trace_printf` chooses between trace-file output and simulator I/O.
- `crisv32f_branch_taken` records branch metadata only when `WITH_PROFILE_MODEL_P` is enabled.
- Several v32 architectural hooks are intentionally stubbed or marked unimplemented via `cgen_rtx_error`: support-register access, `RFG`, `HALT`, `FIDXI/FTAGI/FIDXD/FTAGD`, single-step support warnings.

Dependencies:
- Relies on simulator framework types/macros such as `SIM_CPU`, `SIM_DESC`, `TRACE_FILE`, `STATE_TRACE_DATA`, `CPU_TRACE_DATA`, and `sim_io_printf`.
- Couples tightly with generated CPU accessors like `crisv32f_h_qbit_get`, `crisv32f_h_sr_get`.

Integration role:
- Acts as the hand-written glue layer that generated CGEN code can call into. It centralizes “policy” decisions: what is profiled, what is traced, and which architectural features are unimplemented/no-op in this simulator.

Risks:
- Many macros are intentionally placeholders; architectural operations may silently do nothing (`crisv32f_write_pid_handler`, user-mode transition hook) or fail only when exercised.
- `crisv32f_single_step_enabled` only warns once the feature state becomes observable; single-step semantics are not modeled.
- The profile flags and branch predictor state are mutable shared simulator state; incorrect reset/init elsewhere would skew measurements.

Study notes:
- This header is the quickest map of what the CRIS simulator actually implements versus punts.
- The no-op vs error distinction matters: some features are unsupported hard failures, others are intentionally ignored because GCC testing does not require them.
