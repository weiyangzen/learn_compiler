# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_reg_whitelist.c

Source group: `group-001842-241fb08e5ee9`
Grouped report: `Docs/researches/groups/group-001842-241fb08e5ee9_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_reg_whitelist.c`
- Purpose: builds userspace non-privileged register whitelist programming per engine.
- Important symbols: `register_whitelist[]` RTP table, `xe_reg_whitelist_process_engine()`, `whitelist_apply_to_hwe()`, and pretty-printers.
- Dependencies/integration: uses RTP-to-save/restore processing, engine MMIO base offsets, and emits entries into `hwe->reg_sr` via `RING_FORCE_TO_NONPRIV`.
- Risks: finite hardware slot count (`RING_MAX_NONPRIV_SLOTS`); overflow logs and drops later entries. Table correctness is security-sensitive because it controls user MMIO access.
- Study notes: the RTP table captures platform/engine-specific whitelist policy compactly.
