# Research: sources/bpf-next/drivers/net/ethernet/apm/xgene/Kconfig

Source group: `group-002390-68be64a26b81`
Grouped report: `Docs/researches/groups/group-002390-68be64a26b81_research.md`

## `sources/bpf-next/drivers/net/ethernet/apm/xgene/Kconfig`
- Purpose: enables the original X-Gene Ethernet driver family.
- Important symbols/config: `NET_XGENE` depends on `ARCH_XGENE || COMPILE_TEST` and selects `PHYLIB`, `MDIO_XGENE`, and `GPIOLIB`; module name is `xgene_enet`.
- Dependencies/integration: unlike v2, this symbol explicitly brings in phylib and the dedicated X-Gene MDIO driver.
- Risks/study notes: the `select` list signals that the older driver supports more PHY/board modes and auxiliary hardware paths.
