# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_1_2_offset.h

Source group: `group-001557-a899aa19abef`
Grouped report: `Docs/researches/groups/group-001557-a899aa19abef_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_1_2_offset.h`
- Purpose: UMC 6.1.2 offsets for the same ECC/MCA register family, tagged with `_ARCT`.
- Important symbols/configuration: defines `_ARCT` variants of `EccErrCntSel`, `EccErrCnt`, `MCUMC_STATUST0`, and `MCUMC_ADDRT0`; all use `BASE_IDX 1`.
- Dependencies: pairs with `umc_6_1_2_sh_mask.h`.
- Integration role: same functional role as 6.1.1, but encoded as a different address namespace/base index for this ASIC variant.
- Risks: the primary portability hazard is accidental mixing of non-`_ARCT` and `_ARCT` names or assuming `BASE_IDX 0`.
- Study notes: this file is mostly a namespace/base-index variant of 6.1.1, not a semantic redesign.
