# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_8_14_0_sh_mask.h

Source group: `group-001558-74148c78400e`
Grouped report: `Docs/researches/groups/group-001558-74148c78400e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_8_14_0_sh_mask.h`
- Purpose: field-level decode for the two UMC 8.14.0 GECC registers.
- Important symbols/configuration: `UMCCH0_GeccErrCntSel__GeccErrInt`, `__GeccErrCntEn`, `__PoisonCntEn`; and `UMCCH0_GeccErrCnt` split into corrected and uncorrected count halves.
- Dependencies/integration: meant to be consumed with the 8.14.0 offset header only; field names match the reduced register set and support counter enable/selection plus readback.
- Risks: because there are only count-related fields, callers needing ECC source selection, MCA decode, or fatal control must not assume those definitions exist in this ASIC revision; version skew with 8.7/8.10 naming is easy to miss.
- Study notes: functionally this header is a trimmed subset of the earlier UMC mask headers, useful for quickly comparing how much ECC telemetry surface was retained in 8.14.0.
