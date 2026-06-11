# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/uvd/uvd_4_2_sh_mask.h

Source group: `group-001558-74148c78400e`
Grouped report: `Docs/researches/groups/group-001558-74148c78400e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/uvd/uvd_4_2_sh_mask.h`
- Purpose: UVD 4.2 field definitions for the register map above.
- Important symbols/configuration: functionally similar to 3.1, but with visible additions such as `UVD_LMI_CTRL2__RE_OFFLOAD_EN`, `__RE_OFLD_MIF_WR_REQ_NUM`, and `UVD_VCPU_CNTL__RE_OFFLOAD_EN`, which extend LMI/VCPU control for this revision.
- Dependencies/integration: must be paired with `uvd_4_2_d.h`; the file preserves the same naming pattern as earlier UVD generations, easing conditional compilation in shared driver code.
- Risks: subtle feature additions mean treating 4.2 as “the same as 3.1” would miss real capability/configuration bits; reserved or undocumented interactions around offload controls are not explained here.
- Study notes: the deltas around `RE_OFFLOAD` are the standout study target, because they are the clearest visible hardware-interface change from the earlier UVD mask headers in this subset.
