# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_pf_helpers.h

Source group: `group-001842-241fb08e5ee9`
Grouped report: `Docs/researches/groups/group-001842-241fb08e5ee9_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_pf_helpers.h`
- Purpose: PF convenience/assertion helpers.
- Important symbols: `xe_sriov_pf_assert_vfid`, `xe_sriov_pf_get_totalvfs()`, `xe_sriov_pf_num_vfs()`, `xe_sriov_pf_admin_only()`, `xe_sriov_pf_master_mutex()`, and guard helper declarations.
- Integration role: shared utility layer across PF code.
- Study notes: VFID 0 denotes PF in several PF-side APIs.
