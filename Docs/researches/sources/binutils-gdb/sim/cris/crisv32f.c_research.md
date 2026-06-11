# Research: sources/binutils-gdb/sim/cris/crisv32f.c

Source group: `group-000604-2726ca384387`
Grouped report: `Docs/researches/groups/group-000604-2726ca384387_research.md`

## `sources/binutils-gdb/sim/cris/crisv32f.c`
CRIS v32-specific instantiation of the template plus an extensive hand-written profiling/timing model and a richer interrupt-delivery path.

Important symbols and configuration:
- Defines `WANT_CPU_CRISV32F`, `BASENUM 32`, `CRIS_TLS_REGISTER 2`, and `SPECIFIC_U_*` flags to replace the template’s default unit-model functions.
- Profiling model constants reuse synthetic register-bit positions:
  - `CRIS_BZ_REGNO`, `CRIS_WZ_REGNO` for marker bits
  - `CRIS_MODF_JUMP_MASK`, `CRIS_MODF_MEM_WRITE_MASK`, `CRIS_MOF_REGNO`
- `PENALIZE1(CNT)` increments a specific stall counter and shifts hazard-history windows in `MODEL_CRISV32_DATA`.
- Custom unit models implement hazard/cycle rules for:
  - execution dependencies: `u_exec`, `u_exec_to_sr`, `u_exec_movem`
  - constant fetch/cacheline penalties: `u_const16`, `u_const32`
  - memory hazards: `u_mem`, `u_mem_r`, `u_mem_w`
  - block moves: `u_movem_rtom`, `u_movem_mtor`
  - branch prediction and jump hazards: `u_branch`, `u_jump_r`, `u_jump_sr`, `u_jump`
  - multiply source dependency: `u_multiply`
- `MY(deliver_interrupt)` models v32 interrupt entry more fully:
  - only accepts `CRIS_INT_INT`
  - checks `IBIT_V32`
  - rotates/shifts CCS state, preserves Q bit, forces kernel mode, swaps USP/SP when interrupting user mode
  - stores return PC in `ERP`, writes `EXS` and `EDA`, reads handler entry from `EBP + vec*4`, then updates PC.

Dependencies:
- Relies on `MODEL_CRISV32_DATA` and generated register/SR accessors from `cpuv32.h`.
- Uses `CRIS_MISC_PROFILE` counters and branch predictor state from `cris-sim.h`.
- Uses simulator services `sim_core_read_buffer`, `sim_core_signal`, `bfd_getl32`.

Integration role:
- This is the detailed performance/interrupt model for CRIS v32. It turns the generated instruction semantics into a more cycle-aware simulator by tracking data hazards, cacheline-crossing penalties, and simple branch prediction behavior.

Risks:
- Many hazard rules depend on unit execution ordering, noted explicitly in comments for `u_mem_r` and `u_mem_w`; reordering model-unit invocation would invalidate results.
- Several impossible/unexpected cases still `abort()`, including missing register numbers or unsupported interrupt types.
- The profiling model is intentionally approximate in places and tuned for GCC testing rather than full hardware fidelity.
- Marker-bit reuse (`BZ`/`WZ`) is clever but fragile if future code needs to model writes to those special registers distinctly.

Study notes:
- Start with `MODEL_CRISV32_DATA` in `cpuv32.h`, then read `PENALIZE1` and `u_exec`; most later functions build on that hazard-history mechanism.
- The interrupt path here is materially more complete than v10 and shows how CCS/user-mode state is expected to transition on exception entry.
