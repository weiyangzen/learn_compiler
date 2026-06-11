# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_policy.c

Source group: `group-001835-6f3fc121af5a`
Grouped report: `Docs/researches/groups/group-001835-6f3fc121af5a_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_policy.c`
- Purpose: PF-side policy provisioning to GuC, including `sched_if_idle`, `reset_engine`, `sample_period`, and scheduler-group configuration.
- Important symbols: `pf_push_policy_*()` build/send KLV policy payloads; public setters/getters are `xe_gt_sriov_pf_policy_set_*`; scheduler-group support is initialized by `pf_init_sched_groups()` and provisioned by `xe_gt_sriov_pf_policy_set_sched_groups_mode()`.
- Dependencies/integration: uses GuC CT indirect buffers, KLV helpers, PF master mutex, engine topology iteration, MLRC queue state, and VF provisioning data (`sched_priority` reset side effect).
- Risks: `xe_gt_sriov_pf_policy_reprovision()` ORs error codes and returns generic `-ENXIO`, losing exact failure provenance; scheduler groups are firmware/platform gated and disallowed with active VFs or active MLRC queues; media-slice grouping is hardcoded and explicitly limited by platform assumptions.
- Study notes: scheduler-group logic is the nontrivial part. `supported_modes` is precomputed from GT topology and exposed through debugfs. Policy “sanitize” resets software state, while “reprovision” pushes state back to GuC.
