# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_8_10_0_offset.h

Source group: `group-001558-74148c78400e`
Grouped report: `Docs/researches/groups/group-001558-74148c78400e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_8_10_0_offset.h`
- Purpose: small register-offset header for UMC 8.10.0, defining the address map for GECC counters, MCA status/address reporting, and one GECC control register.
- Important symbols: `regUMCCH0_0_GeccErrCntSel`, `regUMCCH0_0_GeccErrCnt`, `regMCA_UMC_UMC0_MCUMC_STATUST0`, `regMCA_UMC_UMC0_MCUMC_ADDRT0`, `regUMCCH0_0_GeccCtrl`; every register also carries a `*_BASE_IDX` constant, all set to `2`.
- Dependencies/integration: this is only useful paired with the matching `umc_8_10_0_sh_mask.h`, where field masks/shifts for these offsets live; consumer code elsewhere in the AMD DRM stack will combine both headers to read/write per-ASIC UMC registers.
- Risks: no typing or access helpers are provided, so correctness depends entirely on callers choosing the right ASIC family and base index; `reg` naming differs from older `mm` naming in related headers, which increases copy/paste risk across versions.
- Study notes: compared with older UMC generations, this version explicitly exposes `GeccCtrl` and MCA error-reporting registers in the same header, suggesting tighter software handling of ECC/fault reporting paths.
