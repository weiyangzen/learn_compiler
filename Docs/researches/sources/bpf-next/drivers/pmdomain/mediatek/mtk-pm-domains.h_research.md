# Research: sources/bpf-next/drivers/pmdomain/mediatek/mtk-pm-domains.h

Source group: `group-003096-a10fa23e869e`
Grouped report: `Docs/researches/groups/group-003096-a10fa23e869e_research.md`

## `sources/bpf-next/drivers/pmdomain/mediatek/mtk-pm-domains.h`
Purpose: shared schema/macros for the new Mediatek PM-domain driver and SoC tables.

Important symbols/configuration: capability bits `MTK_SCPD_*`, shared SPM register/status macros, bus-protection machinery (`BUS_PROT_WR`, `_IGN`, `_UPDATE`, `_IGN_SUBCLK`), data structures `scpsys_bus_prot_data`, `scpsys_domain_data`, `scpsys_hwv_domain_data`, `scpsys_soc_data`, and enums for RTFF and controller types.

Dependencies: intended for inclusion by all `mtXXXX-pm-domains.h` tables and `mtk-pm-domains.c`.

Integration role: defines the declarative contract between SoC data headers and the runtime driver.

Risks/study notes: `MTK_SCPD_CAPS()` dispatches to either `data` or `hwv_data`, which is why the runtime code can share helpers across direct-control and HWV domains. `SPM_MAX_BUS_PROT_DATA` is fixed at 7, so SoC files with long protection sequences are bounded by this schema.
