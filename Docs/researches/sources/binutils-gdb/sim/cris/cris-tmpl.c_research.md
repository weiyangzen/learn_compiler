# Research: sources/binutils-gdb/sim/cris/cris-tmpl.c

Source group: `group-000604-2726ca384387`
Grouped report: `Docs/researches/groups/group-000604-2726ca384387_research.md`

## `sources/binutils-gdb/sim/cris/cris-tmpl.c`
Template implementation shared by CRIS v10 and v32 backends through macro specialization (`BASENUM`, `MY(...)`, and optional `SPECIFIC_U_*` overrides). It provides common break handling, register accessors, thread-context helpers, per-CPU initialization, and default timing-model units.

Important symbols and configuration:
- `MY(f_break_handler)` dispatches `break` instructions. Implemented cases:
  - `13`: forwards syscall-like handling to `cris_break_13_handler` using registers/SRs as arguments, storing return value in `R10`.
  - `14`: prints `R3`.
  - `15`: reuses Linux-style exit via break 13.
  - default: `abort()`.
- `MY(f_fetch_register)` / `MY(f_store_register)` expose GR access to simulator internals in target byte order.
- Under `WITH_PROFILE_MODEL_P`, `MY(f_model_insn_before)` emits xsim-style per-instruction trace lines and snapshots previous profile state; `MY(f_model_insn_after)` accumulates cycles and ticks pending events.
- Thread support:
  - `MY(set_target_thread_data)` writes the architecture-specific TLS SR.
  - `MY(make_thread_cpu_data)` allocates/copys per-thread CPU state; null `context` currently triggers `memset(...), abort()`.
  - `MY(f_specific_init)` installs thread hooks, CPU-data sizing, and interrupt-delivery callback.
- Default model-unit helpers implement generic timing for `u_stall`, `u_skip4`, `u_exec`, `u_mem`, `u_const16`, `u_const32`, and `u_movem`, with simple PC advancement and limited unaligned accounting.

Dependencies:
- Includes simulator core headers `sim-main.h`, `cgen-mem.h`, `cgen-ops.h`.
- Uses framework services like `CPU_STATE`, `sim_io_printf`, `sim_events_tickn`, `STATE_EVENTS`, `CPU_PROFILE_DATA`, `xmalloc`.
- Requires architecture-specific macro environment from the includer (`BASENUM`, `CRIS_TLS_REGISTER`, possibly `deliver_interrupt` and model-unit overrides).

Integration role:
- This file is the shared implementation skeleton. `crisv10f.c` and `crisv32f.c` pull it in with different macro definitions to generate two architecture-specific variants without duplicating common simulator code.

Risks:
- Inclusion-based templating makes symbol flow non-obvious; behavior depends on preprocessor defines from the includer.
- `make_thread_cpu_data` aborts if no context is passed, so thread creation appears to assume a fully populated template context.
- Default model-unit PC adjustments are annotated as FIXME for PBB/non-PBB correctness; timing model may be approximate outside intended execution paths.
- Break-handler defaults to `abort()` for any unexpected break number.

Study notes:
- Read this file together with the small v10/v32 wrapper files; the wrappers only define architecture-specific constants and override selected model functions.
- The trace and cycle hooks are important if studying why simulator output differs under profiling-enabled builds.
