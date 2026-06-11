# Research: sources/bpf-next/drivers/gpu/drm/xe/regs/xe_mchbar_regs.h

Source group: `group-001831-ef78c693cc9f`
Grouped report: `Docs/researches/groups/group-001831-ef78c693cc9f_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/regs/xe_mchbar_regs.h`
- Purpose: exposes MCHBAR mirror registers related to package power, energy, temperature, and RAPL limits.
- Important symbols: `PCU_CR_PACKAGE_POWER_SKU`, `_UNIT`, `_ENERGY_STATUS`, `_TEMPERATURE`, `_RAPL_LIMIT` and associated bitfields.
- Dependencies: `regs/xe_reg_defs.h` plus `GENMASK_ULL`/`REG_GENMASK`.
- Integration role: telemetry/power-management code can read package limits and units from GT-visible mirrored registers instead of direct PCI MCHBAR discovery.
- Risks: fields are unit-encoded; raw values are not usable without applying `*_UNIT`. Comment says mirror location is PCI-config-defined, but this header hardcodes mirrored base only.
- Study notes: most interesting bits are the power/time unit fields and the split X/Y encodings for windows.
