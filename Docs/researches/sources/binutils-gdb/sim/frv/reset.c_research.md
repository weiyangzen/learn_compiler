# Research: sources/binutils-gdb/sim/frv/reset.c

Source group: `group-000615-0cc8d62ab143`
Grouped report: `Docs/researches/groups/group-000615-0cc8d62ab143_research.md`

## `sources/binutils-gdb/sim/frv/reset.c`
Purpose: implements FR-V simulator lifecycle setup/teardown plus power-on, hardware, and software reset behavior, including cache and reset-register handling.

Important symbols/configuration:
- `frv_initialize(SIM_CPU *current_cpu, SIM_DESC sd)` is the main bring-up routine.
  - Initializes register control first via `frv_register_control_init`.
  - Ensures instruction/data caches are initialized even when command-line-disabled, so software can enable them later.
  - Applies a default profiling CPU frequency of `266000000` if unset.
  - Allocates and attaches one cache-line-sized zeroed memory block at the reset-register region around `RSTR_ADDRESS`.
  - Installs profiling callback `frv_profile_info`, resets profile state fetch/branch addresses to `-1`, and initializes accurate FPU support with `cgen_init_accurate_fpu(..., frvbf_fpu_error)`.
  - Calls `frv_power_on_reset`, then forces `HSR0.ICE`/`HSR0.DCE` to match the original cache-enabled state.
- `frv_term(SIM_DESC sd)` disables model profiling if timer logic had enabled it opportunistically.
- Reset entry points:
  - `frv_power_on_reset`: initializes SPRs and writes `RSTR_INITIAL_VALUE`.
  - `frv_hardware_reset`: initializes SPRs, writes `RSTR_HARDWARE_RESET`, invalidates both caches.
  - `frv_software_reset`: applies selective SPR reset and writes `RSTR_SOFTWARE_RESET`.

Dependencies:
- Includes `defs.h`, `sim-main.h`, `bfd.h`, `cgen-mem.h`.
- Uses simulator/macros/types from the FR-V runtime:
  - CPU/profile/cache accessors such as `CPU_PROFILE_STATE`, `CPU_PROFILE_DATA`, `CPU_INSN_CACHE`, `CPU_DATA_CACHE`
  - cache helpers `CACHE_INITIALIZED`, `frv_cache_init`, `frv_cache_enabled`, `frv_cache_invalidate_all`
  - memory APIs `sim_core_attach`, `frvbf_mem_set_SI`, `SETMEMSI`
  - register macros `GET_HSR0`, `SET_HSR0`, `SET_HSR0_ICE`, `CLEAR_HSR0_ICE`, `SET_HSR0_DCE`, `CLEAR_HSR0_DCE`

Integration role:
- This file is the bridge between low-level architectural reset semantics and simulator infrastructure such as memory mapping, cache state, FPU modeling, and profiling.
- It depends on register-control code to define correct SPR startup/reset behavior, and on cache/memory layers to materialize the reset-status register in simulated memory.

Risks:
- Correctness depends on `frv_register_control_init` happening before any SPR-dependent configuration; that ordering is explicitly documented and critical.
- The reset-register backing memory is sized from cache line sizes and aligned by masking; if cache line configuration is wrong, the mapped region could be mis-sized or misplaced.
- Power-on/hardware reset intentionally leave GR/FR/CPR undefined; test code must not assume deterministic values there.
- Memory writes choose cached or uncached helpers based on data-cache enablement; bugs in that branching could make reset state observable inconsistently.

Study notes:
- The most interesting design detail is that caches are always initialized structurally, even when disabled functionally, because software can toggle them later.
- `frv_power_on_reset` and `frv_hardware_reset` both call `frv_initialize_spr`, while software reset calls `frv_reset_spr`; that distinction likely mirrors architectural reset classes.
- `frv_term` shows profiling can be side-effectfully enabled by timer behavior, so profiling state is not purely a startup configuration concern.
