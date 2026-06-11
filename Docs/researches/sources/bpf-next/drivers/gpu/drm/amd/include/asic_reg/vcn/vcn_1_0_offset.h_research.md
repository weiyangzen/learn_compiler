# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_1_0_offset.h

Source group: `group-001560-89516873b31e`
Grouped report: `Docs/researches/groups/group-001560-89516873b31e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_1_0_offset.h`
Purpose: VCN 1.0/UVD-derived offset map covering power-gating, generic decode, JPEG/NPDEC, core decode, rings, LMI, MPC, semaphores, scratch/context, and status blocks. Important symbols include `mmUVD_POWER_STATUS`, many scratch registers, `mmUVD_JPEG_*`, `mmUVD_GPCOM_*`, `mmUVD_UDEC*_ADDR_CONFIG`, `mmUVD_SUVD_CGC_*`, `mmUVD_CGC_*`, `mmUVD_LMI_*`, `mmUVD_RBC_*`, `mmUVD_SEMA_*`, and multi-ring registers up to `RB_BASE_LO4/RPTR4`; `BASE_IDX` is consistently `1` here. Integration role: offset companion to mask headers like the visible `uvd_7_0_sh_mask.h`; risks are the breadth of the address space, many near-duplicate register families, and easy confusion between legacy UVD naming and VCN-era functional blocks.
