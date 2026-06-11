# Research: sources/bpf-next/drivers/gpu/drm/radeon/trinityd.h

Source group: `group-001799-528ca70de204`
Grouped report: `Docs/researches/groups/group-001799-528ca70de204_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/trinityd.h`
- Purpose: register map and bitfield definitions for Trinity DPM/SMU/MMIO programming.
- Important symbols/configuration: defines SMU DPM state-table layout, thermal control, NB P-state config, CAC, clock/power gating, SMC mailbox registers, and generic DPM status bits. `TRINITY_SIZEOF_DPM_STATE_TABLE` in `trinity_dpm.h` depends on these offsets.
- Dependencies/integration: consumed by both `trinity_dpm.c` and `trinity_smc.c`; macros are written via `RREG32*`/`WREG32*` helpers from Radeon core.
- Risks: bitfield macros do not validate width/range; wrong field values will silently program hardware. This header is also a single source of truth for many “magic” numbers used elsewhere.
- Study notes: reading this alongside the per-level setters in `trinity_dpm.c` makes the state-table writes much easier to decode.
