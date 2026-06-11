# Research: sources/binutils-gdb/sim/frv/registers.h

Source group: `group-000615-0cc8d62ab143`
Grouped report: `Docs/researches/groups/group-000615-0cc8d62ab143_research.md`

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
