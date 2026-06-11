# Research: sources/bpf-next/drivers/pmdomain/mediatek/mt8196-pm-domains.h

Source group: `group-003096-a10fa23e869e`
Grouped report: `Docs/researches/groups/group-003096-a10fa23e869e_research.md`

## `sources/bpf-next/drivers/pmdomain/mediatek/mt8196-pm-domains.h`
Purpose: MT8196/MT6991 power-domain metadata covering both direct-control domains and hardware-voter-managed domains.

Important symbols/configuration: local INFRA/SPM bus-protection register definitions; `scpsys_domain_data_mt8196[]` for direct-control blocks; `scpsys_hwv_domain_data_mt8196[]` and `hfrpsys_hwv_domain_data_mt8196[]` for HW voter domains; three exported `scpsys_soc_data` instances with different `type` values.

Dependencies: `mediatek,mt8196-power.h`, shared schema including `SCPSYS_MTCMOS_TYPE_DIRECT_CTL` and `SCPSYS_MTCMOS_TYPE_HW_VOTER`.

Integration role: enables one driver source to bind three MT8196-compatible controller flavors: classic direct control, SCP HWV, and HFRP HWV.

Risks/study notes: this is the only file here that mixes direct-control and HW-voter tables in one SoC family, so understanding `type` dispatch in `mtk-pm-domains.c` is essential. Modem and RTFF-related caps appear only here and drive special sequencing paths. The file also introduces SPM-backed bus protection, not just INFRA/SMI.
