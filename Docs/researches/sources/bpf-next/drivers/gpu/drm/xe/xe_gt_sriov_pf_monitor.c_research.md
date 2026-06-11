# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_monitor.c

Source group: `group-001835-6f3fc121af5a`
Grouped report: `Docs/researches/groups/group-001835-6f3fc121af5a_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_monitor.c`
- Purpose: PF-side adverse-event accounting for VF threshold notifications from GuC.
- Important symbols: `xe_gt_sriov_pf_monitor_process_guc2pf()` parses `GUC_ACTION_GUC2PF_ADVERSE_EVENT`; `xe_gt_sriov_pf_monitor_flr()` clears counters on VF FLR; `xe_gt_sriov_pf_monitor_print_events()` dumps counters per VF.
- Dependencies/integration: uses threshold key/index helpers and PF config to print threshold values; monitor reset is called from PF FLR reset flow.
- Risks: unknown threshold keys are logged and returned as errors; counters are plain increments in per-VF metadata with no locking, assuming serialized event handling.
- Study notes: this is observability only; no throttling or policy action is taken from events here.
