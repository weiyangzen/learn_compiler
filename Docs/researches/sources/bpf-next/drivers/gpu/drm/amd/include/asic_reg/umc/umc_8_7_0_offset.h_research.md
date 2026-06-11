# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_8_7_0_offset.h

Source group: `group-001558-74148c78400e`
Grouped report: `Docs/researches/groups/group-001558-74148c78400e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_8_7_0_offset.h`
- Purpose: UMC 8.7.0 register-offset header for GECC counters and MCA status/address reporting.
- Important symbols: `mmUMCCH0_0_GeccErrCntSel`, `mmUMCCH0_0_GeccErrCnt`, `mmMCA_UMC_UMC0_MCUMC_STATUST0`, `mmMCA_UMC_UMC0_MCUMC_ADDRT0`; all `*_BASE_IDX` values are `0`.
- Dependencies/integration: sibling `umc_8_7_0_sh_mask.h` provides the field layout; this older header uses `mm` prefixes rather than `reg`, so code generators or common helpers likely branch on naming convention externally.
- Risks: the file has only four offsets and no GECC control register, so software ported from 8.10.0 must not assume `GeccCtrl` exists; the formatting irregularity on the final `BASE_IDX` line suggests generated content that should not be hand-edited.
- Study notes: relative to 8.10.0, the visible differences are mostly naming/base-index changes plus the missing control register, which is useful when auditing per-generation compatibility code.
