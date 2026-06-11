# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_guc_submit.c

Source group: `group-001838-c521ed12b5f3`
Grouped report: `Docs/researches/groups/group-001838-c521ed12b5f3_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_submit.c`
- Purpose: primary GuC submission backend for `xe_exec_queue`; owns queue registration/deregistration, scheduling enable/disable, job submission, timeout/TDR handling, VF pause/unpause flows, multi-LRC and multi-queue group support, and snapshot/debug support.
- Important symbols/configuration: atomic `EXEC_QUEUE_STATE_*` bitfield tracks queue lifecycle; `xe_guc_submit_init/enable/disable/start/stop/pause/unpause/reset_prepare`; `register_exec_queue()` selects normal vs MLRC vs multi-queue registration H2G actions; `submit_exec_queue()` emits `XE_GUC_ACTION_SCHED_CONTEXT*`; `guc_exec_queue_timedout_job()` is the main hang policy; `xe_guc_exec_queue_snapshot_*()` captures per-queue crash state.
- Dependencies/integration: tightly coupled to `xe_guc_ct` transport, `xe_sched`/DRM scheduler, `xe_lrc`, `xe_exec_queue`, GuC ABI headers, `xe_guc_id_mgr`, `xe_vm`, and GT reset/devcoredump paths; installs `guc_exec_queue_ops` into `gt->exec_queue_ops` during init.
- Risks: dense concurrent state machine with atomic bits, wait queues, CT callbacks, and async destroy work; several timeout/recovery branches intentionally trigger GT reset on missed GuC responses; multi-queue CGP sync assumes serialized updates and outstanding-at-most-one request; VF pause/unpause replay logic is subtle and easy to regress.
