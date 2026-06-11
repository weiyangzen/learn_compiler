# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_pf_control.c

Source group: `group-001842-241fb08e5ee9`
Grouped report: `Docs/researches/groups/group-001842-241fb08e5ee9_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_pf_control.c`
- Purpose: PF-side VF control orchestration across all GTs.
- Important symbols: pause/resume/stop/reset/FLR sync helpers and migration trigger/finish helpers for save/restore.
- Dependencies/integration: delegates real work to GT-level PF control/migration functions and packet-save initialization.
- Risks: error aggregation is coarse (`result ? -EUCLEAN : err`), so mixed per-GT failures collapse into generic failure. Ordering matters for reset and migration flows.
- Study notes: this is device-level fan-out; GT-level implementations hold the detailed mechanics.
