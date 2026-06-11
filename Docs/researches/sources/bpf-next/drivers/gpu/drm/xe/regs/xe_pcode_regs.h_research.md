# Research: sources/bpf-next/drivers/gpu/drm/xe/regs/xe_pcode_regs.h

Source group: `group-001831-ef78c693cc9f`
Grouped report: `Docs/researches/groups/group-001831-ef78c693cc9f_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/regs/xe_pcode_regs.h`
- Purpose: PCODE/telemetry-facing GT MMIO register addresses for power/energy and Battlemage thermals/fans.
- Important symbols: PVC package/energy registers and Battlemage `BMG_FAN_*`, `BMG_VRAM_TEMPERATURE_N`, `BMG_PACKAGE_TEMPERATURE`.
- Dependencies: `regs/xe_reg_defs.h`; `BMG_VRAM_TEMPERATURE_N(n)` uses `sizeof(u32)` but this header does not include a type header directly.
- Integration role: read-only interface for platform telemetry, power limits, and temperatures via GT MMIO-visible PCODE space.
- Risks: raw temperature fields include sign and masked payload; consumers must decode signed values correctly.
- Study notes: this is a platform-specific overlay header, especially for PVC and BMG.
