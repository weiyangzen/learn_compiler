# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_reg_sr.c

Source group: `group-001842-241fb08e5ee9`
Grouped report: `Docs/researches/groups/group-001842-241fb08e5ee9_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_reg_sr.c`
- Purpose: register save/restore accumulator and MMIO applier.
- Important symbols: `xe_reg_sr_init()`, `xe_reg_sr_add()`, `xe_reg_sr_apply_mmio()`, `xe_reg_sr_dump()`, `xe_reg_sr_readback_check()`, `xe_reg_sr_lrc_check()`.
- Dependencies/integration: stores merged register programming in an xarray keyed by MMIO address; applies through normal or MCR MMIO reads/writes under forcewake.
- Risks: `compatible_entries()` rejects overlapping bit programming, so table authors must ensure disjoint masks. Non-masked registers may require read-modify-write; masked ones depend on upper-16-bit protocol.
- Study notes: core utility behind workaround and whitelist table processing.
