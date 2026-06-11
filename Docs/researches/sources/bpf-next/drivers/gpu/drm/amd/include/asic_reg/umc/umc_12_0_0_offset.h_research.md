# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_12_0_0_offset.h

Source group: `group-001557-a899aa19abef`
Grouped report: `Docs/researches/groups/group-001557-a899aa19abef_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_12_0_0_offset.h`
- Purpose: minimal UMC 12.0.0 register address map.
- Important symbols/configuration: defines offsets for on-die ECC counter select/count (`regUMCCH0_OdEccCntSel`, `regUMCCH0_OdEccErrCnt`) and MCA error status/address registers (`regMCA_UMC_UMC0_MCUMC_STATUST0`, `regMCA_UMC_UMC0_MCUMC_ADDRT0`), each with `BASE_IDX 0`.
- Dependencies: intended to be used with the matching `umc_12_0_0_sh_mask.h` field definitions and register access helpers.
- Integration role: provides the address half of the register-description pair for ECC telemetry and MCA fault decoding on UMC 12.x.
- Risks: only a tiny subset of UMC is described here, so code must not assume full coverage; naming uses `reg...` rather than `mm...`, which matters if other generations are mixed in.
- Study notes: map each offset directly to its bitfield section in the corresponding `sh_mask` header.
