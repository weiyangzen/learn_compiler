# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_0_sh_mask.h

Source group: `group-001557-a899aa19abef`
Grouped report: `Docs/researches/groups/group-001557-a899aa19abef_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_0_sh_mask.h`
- Purpose: field definitions for the small UMC 6.0 register subset.
- Important symbols/configuration: `UMCCH0_0_EccCtrl` exposes `WrEccEn` and `RdEccEn`; `UMCCH0_0_UMC_CONFIG` exposes `DramReady`; `UMCCH0_0_UmcLocalCap` exposes `EccDis`.
- Dependencies: used with the 6.0 offsets/defaults; naming is channel-0-centric even though offsets exist for four channels.
- Integration role: enough to toggle/check ECC and determine whether DRAM is ready or ECC capability is disabled.
- Risks: the header only names channel-0 fields, so generic multi-channel code must reuse these masks with different per-channel addresses; minimal field coverage may hide other required config bits.
- Study notes: this generation’s visible interface is much simpler than later 6.1.x/12.x ECC telemetry headers.
