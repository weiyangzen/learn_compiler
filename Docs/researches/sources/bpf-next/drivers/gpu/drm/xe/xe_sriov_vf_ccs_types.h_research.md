# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_vf_ccs_types.h

Source group: `group-001843-4c0949228340`
Grouped report: `Docs/researches/groups/group-001843-4c0949228340_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_vf_ccs_types.h`
- Purpose: Defines VF CCS context/state containers.
- Important symbols/config: `enum xe_sriov_vf_ccs_rw_ctxs` (`READ`, `WRITE`, `COUNT`), `for_each_ccs_rw_ctx`, `struct xe_sriov_vf_ccs_ctx` with `mig_q` and `ccs_bb_pool`, and `struct xe_sriov_vf_ccs` with the two contexts plus `initialized`.
- Dependencies/integration/risk/study: Embedded in `xe_device_vf`. This file is the compact state map behind the larger CCS implementation.
