# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_1_1_offset.h

Source group: `group-001557-a899aa19abef`
Grouped report: `Docs/researches/groups/group-001557-a899aa19abef_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_1_1_offset.h`
- Purpose: UMC 6.1.1 offsets for ECC error counting and MCA reporting.
- Important symbols/configuration: `mmUMCCH0_0_EccErrCntSel`, `mmUMCCH0_0_EccErrCnt`, `mmMCA_UMC_UMC0_MCUMC_STATUST0`, `mmMCA_UMC_UMC0_MCUMC_ADDRT0`, all `BASE_IDX 0`.
- Dependencies: pairs with `umc_6_1_1_sh_mask.h`.
- Integration role: address layer for selecting ECC count sources and reading machine-check status/address information.
- Risks: only channel 0 / UMC0 appears here; broader instance mapping is outside the visible subset.
- Study notes: compare directly with 6.1.2 and 12.0.0; the register set is nearly the same, but naming/base-index conventions change.
