# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/uvd/uvd_7_0_sh_mask.h

Source group: `group-001560-89516873b31e`
Grouped report: `Docs/researches/groups/group-001560-89516873b31e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/uvd/uvd_7_0_sh_mask.h`
Purpose: bitfield catalog for UVD 7.0/early VCN-era video blocks, spanning power-gating, decode/JPEG address config, ring buffers, cache BARs, clock gating, soft reset, semaphore timeout, firmware status, and scratch/context registers. Important symbols are the `__SHIFT`/`__MASK` pairs for `UVD_POWER_STATUS`, `UVD_DPG_RBC_*`, `UVD_JPEG/UDEC*_ADDR_CONFIG`, `UVD_SUVD_CGC_*`, `UVD_CGC_*`, `UVD_LMI_*`, `UVD_SOFT_RESET`, `UVD_STATUS`, `UVD_SEMA_*`, and `UVD_FW_STATUS`. Integration role: paired with register-offset headers so driver MMIO code can assemble fields safely; risks are version-specific misuse, duplicated-looking families (`RB_*`, `RB_*2`, `RB_*3`, `JRBC_*`, JPEG/UDEC DB/DBW variants), and subtle alignment/width requirements such as shifted ring-base fields and many full-width BAR/value masks. Study notes: read by addressBlock (`uvd_pg_dec`, `uvdnpdec`, `uvddec`) and by concern (power, memory layout, rings, gating, reset, FW/semaphore state).
