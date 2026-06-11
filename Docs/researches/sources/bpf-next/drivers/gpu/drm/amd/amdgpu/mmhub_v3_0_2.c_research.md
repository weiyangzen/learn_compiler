# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmhub_v3_0_2.c

Source group: `group-001352-abc599e23d42`
Grouped report: `Docs/researches/groups/group-001352-abc599e23d42_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmhub_v3_0_2.c`
Purpose: MMHUB v3.0.2 implementation, largely parallel to v3.0.1 but with more explicit SR-IOV handling. Important symbols: same core helper set as v3.0.1 plus `hub->vm_l2_bank_select_reserved_cid2` initialization; `mmhub_client_ids_v3_0_2` has a different client map; `mmhub_v3_0_2_set_fault_enable_default()` returns early for VFs; clock-gating/light-sleep helpers and `get_clockgating()` are left as `//TODO`. Dependencies: same MMHUB/SOC15 infrastructure, plus `amdgpu_sriov_vf()` checks. Integration role: versioned drop-in for slightly newer MMHUB hardware. Risks: unimplemented clock-gating read/write means exported ops exist but effectively do nothing useful; behavior differs from v3.0.1 around protected registers, so comparing bugs across versions must account for VF/PF ownership. Study notes: this file is a good example of AMDGPU’s pattern of cloning per-IP code and only patching deltas.
