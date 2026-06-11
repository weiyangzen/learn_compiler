# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_service_types.h

Source group: `group-001835-6f3fc121af5a`
Grouped report: `Docs/researches/groups/group-001835-6f3fc121af5a_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_service_types.h`
- Purpose: defines PF service state stored per GT.
- Important symbols: `xe_gt_sriov_pf_service_version`, `xe_gt_sriov_pf_service_runtime_regs`, `xe_gt_sriov_pf_service`.
- Dependencies/integration: per-VF negotiated version is also reused in PF metadata and VF-side state.
- Risks/study notes: runtime data is cached as parallel `regs` and `values` arrays, not a packed transport format.
