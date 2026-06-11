# Research: sources/bpf-next/drivers/gpu/drm/xe/regs/xe_pmt.h

Source group: `group-001831-ef78c693cc9f`
Grouped report: `Docs/researches/groups/group-001831-ef78c693cc9f_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/regs/xe_pmt.h`
- Purpose: offsets for PMT/telemetry discovery and residency counters on Battlemage.
- Important symbols: `BMG_DISCOVERY_OFFSET`, `PUNIT_TELEMETRY_GUID`, energy package/card masks, residency offsets (`BMG_G2/G6/G7/G8/G10_RESIDENCY_OFFSET`), and PCIe link residency offsets.
- Dependencies: `xe_regs.h` for `SOC_BASE`; `REG_GENMASK64`.
- Integration role: telemetry code can locate PMT discovery blocks and interpret residency/energy records.
- Risks: this is offset-only metadata; correctness depends on external PMT table parsing and data layout.
- Study notes: note distinction between discovery base and telemetry base; offsets here look like payload-relative positions, not full MMIO registers.
