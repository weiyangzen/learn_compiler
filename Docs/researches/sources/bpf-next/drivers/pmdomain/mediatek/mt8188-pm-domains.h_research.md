# Research: sources/bpf-next/drivers/pmdomain/mediatek/mt8188-pm-domains.h

Source group: `group-003096-a10fa23e869e`
Grouped report: `Docs/researches/groups/group-003096-a10fa23e869e_research.md`

## `sources/bpf-next/drivers/pmdomain/mediatek/mt8188-pm-domains.h`
Purpose: MT8188 SCPSYS data tables with direct-control domains, external buck isolation, and always-on ADSP pieces.

Important symbols/configuration: `scpsys_bus_prot_blocks_mt8188[]`, large `scpsys_domain_data_mt8188[]`; domains include GPU tiers, PCIe/PEXTP, ethernet, HDMI/DP, ADSP split, audio, VPP/VDO pipelines, codec, IMG/CAM vcores. Uses `ext_buck_iso_offs/mask` and caps like `EXT_BUCK_ISO`, `ALWAYS_ON`, `SRAM_ISO`.

Dependencies: `mediatek,mt8188-power.h`, shared PM-domain schema.

Integration role: exercises most advanced direct-control features in `mtk-pm-domains.c`, especially external buck isolation and multi-step protection.

Risks/study notes: several names expose hierarchy (`img_vcore`, `cam_vcore`, `adsp_ao`) rather than leaf IPs, so consumers may need to model supply dependencies carefully. `CSIRX_TOP` is named `"pextp_csirx_top"`, which is unusual and worth checking against DT expectations.
