# Research: sources/bpf-next/drivers/gpu/drm/xe/regs/xe_regs.h

Source group: `group-001831-ef78c693cc9f`
Grouped report: `Docs/researches/groups/group-001831-ef78c693cc9f_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/regs/xe_regs.h`
- Purpose: base/common non-block-specific Xe register definitions, especially SoC base and a few global control/telemetry registers.
- Important symbols: `SOC_BASE`, `GU_CNTL*`, `GU_DEBUG`, `VIRTUAL_CTRL_REG`, `XEHP_MTCFG_ADDR`, `GGC`, `DSMBASE`, `STOLEN_RESERVED`, Meteor Lake frequency/state regs, `VF_CAP_REG`, `PVC_RP_STATE_CAP`.
- Dependencies: `regs/xe_reg_defs.h`.
- Integration role: shared base header imported by more specialized register maps and general device-init/runtime code.
- Risks: combines virtualization, stolen memory, frequency, and tile count in one header; consumers must not assume platform universality of every register.
- Study notes: `SOC_BASE` is reused by several other headers; this file is the anchor for SoC-relative address construction.
