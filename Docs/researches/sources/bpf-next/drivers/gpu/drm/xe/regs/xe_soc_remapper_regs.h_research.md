# Research: sources/bpf-next/drivers/gpu/drm/xe/regs/xe_soc_remapper_regs.h

Source group: `group-001831-ef78c693cc9f`
Grouped report: `Docs/researches/groups/group-001831-ef78c693cc9f_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/regs/xe_soc_remapper_regs.h`
- Purpose: small SoC remapper register header.
- Important symbols: `SG_REMAP_INDEX1`, `SG_REMAP_TELEM_MASK`, `SG_REMAP_SYSCTRL_MASK`.
- Dependencies: `xe_regs.h` for `SOC_BASE`.
- Integration role: likely used to configure/inspect remapped telemetry/system-control windows in SoC space.
- Risks: minimal documentation; meaning of remap fields must come from callers or hardware spec.
- Study notes: pairs naturally with `xe_i2c_regs.h`, which also exposes remap-related SoC registers.
