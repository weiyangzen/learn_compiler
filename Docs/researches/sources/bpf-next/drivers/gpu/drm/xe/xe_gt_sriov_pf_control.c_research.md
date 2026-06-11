# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_control.c

Source group: `group-001835-6f3fc121af5a`
Grouped report: `Docs/researches/groups/group-001835-6f3fc121af5a_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_control.c`
- Purpose: PF-side SR-IOV VF lifecycle controller. It implements per-VF async state machines for `pause`, `resume`, `save`, `restore`, `stop`, and `FLR`, plus GuC event handling and worker scheduling.
- Important symbols: `guc_action_vf_control_cmd()` builds PF2GUC control messages; `pf_enter/exit/check_*` manage bitset state; public entry points include `xe_gt_sriov_pf_control_pause_vf()`, `*_resume_vf()`, `*_trigger_save_vf()`, `*_finish_restore_vf()`, `*_trigger_flr()`, `*_wait_flr()`. `pf_process_vf_state_machine()` is the worker dispatcher.
- Dependencies/integration: relies on GuC CT (`xe_guc_ct_send_block`), ABI fields from `guc_actions_sriov_abi.h`, migration helpers (`xe_gt_sriov_pf_migration_*`), config sanitization, PF service reset, monitor cleanup, and shared per-VF metadata in `gt->sriov.pf.vfs[vfid]`. `xe_gt_sriov_pf_control_process_guc2pf()` is the GuC->PF event ingress.
- Risks: state is represented by many independent bits, so correctness depends on disciplined enter/exit ordering; several paths intentionally tolerate out-of-order GuC completion events and mark `MISMATCH`; worker/list logic is lock-protected only around queueing, while state bit operations are lockless atomic bitops; timeout values are hardcoded by state and may be platform-sensitive.
- Study notes: read the DOC diagrams first, then trace one operation end-to-end through `*_enter_wip()`, worker transition functions, GuC done handlers, and final `pf_exit_vf_wip()`. Save/restore are ring-driven producer/consumer flows rather than simple RPCs.
