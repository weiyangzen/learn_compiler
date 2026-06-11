# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/uvd/uvd_5_0_d.h

Source group: `group-001558-74148c78400e`
Grouped report: `Docs/researches/groups/group-001558-74148c78400e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/uvd/uvd_5_0_d.h`
- Purpose: UVD 5.0 register-address header with a broader surface than 4.x, adding VMID, 64-bit BAR, SUVD, JPEG, and expanded PGFSM/MIF-related registers.
- Important symbols/configuration: new-looking groups include 64-bit BAR registers (`mmUVD_LMI_*_64BIT_BAR_*`), VMID control (`mmUVD_LMI_RBC_*_VMID`, `ixUVD_LMI_VMID_INTERNAL*`), SUVD clock gating (`mmUVD_SUVD_CGC_*`), additional PGFSM read tiles, direct `mmUVD_MIF_*ADDR_CONFIG` registers, and `mmUVD_JPEG_ADDR_CONFIG`.
- Dependencies/integration: this header likely supports a more featureful driver path than 3.x/4.x; it naturally pairs with the 5.0 enum header in this subset, though no 5.0 mask header is shown here.
- Risks: absent field masks in the prompt mean this file alone is insufficient for safe programming; mixed legacy and new register naming makes it easy to confuse old RBC base semantics with newer VMID/BAR-based addressing.
- Study notes: this is the clearest generation jump in the UVD subset, especially around memory addressing and block partitioning, and is the best place to study how UVD became more VM-aware.
