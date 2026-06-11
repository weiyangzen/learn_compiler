## `sources/binutils-gdb/sim/frv/registers.h`
Purpose: declares FR-V simulator register inventory limits, special-purpose-register control metadata, and the API used to initialize/reset register state and enforce access control.

Important symbols/configuration:
- `FRV_MAX_GR`, `FRV_MAX_FR`, `FRV_MAX_CPR`, `FRV_MAX_SPR` define architectural upper bounds for general, floating-point, coprocessor, and special-purpose registers.
- `FRV_SPR_CONTROL_INFO` models per-SPR behavior:
  - `init_value`, `reset_value`, `reset_mask`, `read_only_mask` govern startup/reset semantics and writable bits.
  - `implemented` and `supervisor` are feature/access flags.
- `FRV_REGISTER_CONTROL` aggregates available FR/CPR counts plus the SPR control table pointer.
- Access APIs split read/write/supervisor validation:
  - `frv_check_spr_access`, `frv_check_spr_read_access`, `frv_check_spr_write_access`
  - `frv_check_register_access`, `frv_check_gr_access`, `frv_check_fr_access`
- Availability query APIs (`frv_fr_registers_available`, `frv_gr_registers_available`) suggest runtime-configured register-file sizing rather than fixed unconditional exposure.

Dependencies:
- Relies on simulator-defined scalar/types like `USI`, `UINT`, `SI`, and opaque `SIM_CPU *`.
- Exposes interfaces that other simulator subsystems must call before using SPR values or validating register references.

Integration role:
- This header is the contract between FR-V CPU/reset/decoder/execution code and register-policy logic.
- `frv_register_control_init` must run early, because later initialization may depend on register implementation and reset metadata.
- Reset helpers separate “initialize all SPRs” from “software reset selected bits,” which aligns with the distinct reset flows seen in `reset.c`.

Risks:
- `char` fields for boolean state are compact but easy to misuse if code assumes strict `0/1`.
- `FRV_MAX_SPR` is large (`4096`); any dense backing table must be fully initialized or access checks risk reading garbage.
- The API surface enforces policy by convention; callers that bypass these helpers could violate supervisor/read-only rules.

Study notes:
- To understand actual register behavior, the next file to inspect would be the implementation of `frv_register_control_init`, `frv_initialize_spr`, and `frv_reset_spr`.
- `reset_mask` versus `read_only_mask` is likely central to modeling architectural reset semantics precisely.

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
