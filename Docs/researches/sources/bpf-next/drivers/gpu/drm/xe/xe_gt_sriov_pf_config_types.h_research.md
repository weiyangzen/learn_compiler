# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_config_types.h

Source group: `group-001834-0e0f060c8bb2`
Grouped report: `Docs/researches/groups/group-001834-0e0f060c8bb2_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_config_types.h`
Purpose: defines the persistent in-memory PF bookkeeping for per-VF provisioning and PF spare reservations. Important symbols/config: `struct xe_gt_sriov_config` with `ggtt_region`, `lmem_obj`, context/doorbell ranges, per-scheduler-group `exec_quantum` and `preempt_timeout`, `sched_priority`, and threshold array; plus `struct xe_gt_sriov_spare_config` for PF-reserved GGTT/LMEM/context/doorbell capacity. Dependencies/integration: these structs back almost every operation in `xe_gt_sriov_pf_config.c` and are the software mirror of pushed GuC config. Risks/study: field layout reflects resource semantics directly, so it is effectively ABI-like for save/restore logic inside this subsystem.
