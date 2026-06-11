# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gsc.c

Source group: `group-001834-0e0f060c8bb2`
Grouped report: `Docs/researches/groups/group-001834-0e0f060c8bb2_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gsc.c`
Purpose: owns GSC firmware lifecycle on a GT: init gating, post-hwconfig resource setup, async FW load, compatibility-version query, proxy startup, stop preparation, IRQ-driven work, and status/debug printing. Important symbols/config: `gsc_upload()`, `gsc_upload_and_init()`, `gsc_work()`, `GSC_ACTION_*`, `gsc_fw_wait()`, `query_compatibility_version()`, `xe->needs_flr_on_fini`, WA hooks `14018094691` and `14015076503`, media-GT-only policy, and Battlemage “missing FW is acceptable” behavior. Dependencies/integration: ties together `xe_uc_fw`, `xe_gsc_submit`, `xe_gsc_proxy`, MMIO/forcewake, `xe_huc`, workqueues, exec queues, BOs, and GT reset/sanitize paths. Risks/study: uses CPU `memcpy` into stolen memory as a workaround, performs blocking fence/MMIO waits, marks device wedged on GSC engine-reset timeout, and deliberately avoids retrying previous load failures because hardware is assumed stuck until FLR/D3cold.
