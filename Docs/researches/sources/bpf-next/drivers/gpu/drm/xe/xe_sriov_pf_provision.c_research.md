# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_pf_provision.c

Source group: `group-001843-4c0949228340`
Grouped report: `Docs/researches/groups/group-001843-4c0949228340_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_pf_provision.c`
- Purpose: PF-side SR-IOV provisioning logic for VF resource policy, execution quantum, preemption timeout, scheduling priority, and VRAM quota; also owns AUTO vs CUSTOM provisioning mode behavior.
- Important symbols/config: `xe_sriov_pf_provision_set_mode()`, `xe_sriov_pf_provision_*_{apply,query}_vf_*()`, `pf_provision_vfs()`, `pf_unprovision_vfs()`, `vram_per_tile()`, `pf_report_unclean()`. AUTO mode provisions/releases VFs on enable/disable; CUSTOM preserves allocations across VF disable. Most bulk/VF EQ/PT/VRAM paths take `xe_sriov_pf_master_mutex(xe)`.
- Dependencies/integration/risk/study: Integrates with GT/tile config backends (`xe_gt_sriov_pf_config_*`, `xe_gt_sriov_pf_policy_*`), LMTT page-size alignment, and PF state in `xe->sriov.pf.provision`. Query APIs enforce cross-GT consistency via `-EUCLEAN`; apply/bulk loops keep going after per-GT errors and return the first failure, so partial multi-GT provisioning is possible and worth tracing from callers.
