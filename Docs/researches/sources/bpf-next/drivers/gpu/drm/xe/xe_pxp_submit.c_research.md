# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_pxp_submit.c

Source group: `group-001842-241fb08e5ee9`
Grouped report: `Docs/researches/groups/group-001842-241fb08e5ee9_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pxp_submit.c`
- Purpose: builds and submits the actual PXP control traffic to VCS and GSCCS/GSC firmware.
- Important symbols: resource allocators (`allocate_vcs_execution_resources()`, `allocate_gsc_client_resources()`), emitters for VCS batch commands, `xe_pxp_submit_session_termination()`, `xe_pxp_submit_session_init()`, `xe_pxp_submit_session_invalidation()`, and `gsccs_send_message()`.
- Dependencies/integration: touches exec queues, BO/VM binding, scheduler jobs, GSC headers/ABI structs, MI/MFX/GSC instruction encodings, and firmware status/error decoding.
- Risks: firmware protocol handling is timing-sensitive. `gsccs_send_message()` retries `PENDING` up to 2s total, assumes BO is mapped at PPGTT address 0, and truncates oversized replies. Failure paths can leave PXP unusable until restart.
- Study notes: this file is the ABI-heavy part of PXP; the command/header structs and status codes are the key material to inspect.
