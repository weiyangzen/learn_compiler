# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/Kconfig

Source group: `group-002461-5c1f2d9e0b5a`
Grouped report: `Docs/researches/groups/group-002461-5c1f2d9e0b5a_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/Kconfig`
- Purpose: Kconfig menu for Hisilicon Ethernet drivers/frameworks.
- Important symbols/config: vendor gate `NET_VENDOR_HISILICON`; platform drivers `HIX5HD2_GMAC`, `HISI_FEMAC`, `HIP04_ETH`, `HIBMCGE`; framework layers `HNS`, `HNS_MDIO`, `HNS_DSAF`, `HNS_ENET`, `HNS3`, `HNS3_HCLGE`, `HNS3_HCLGEVF`, `HNS3_ENET`, `HNS3_DCB`.
- Dependencies/integration: encodes build-time dependencies on `PCI`, `OF`, `ACPI`, `PHYLIB`, `PAGE_POOL`, `MFD_SYSCON`, `DCB`, `INET`, `64BIT`, etc.; controls which subdirectories the Makefiles build.
- Risks/study notes: `HI13X1_GMAC` is a bool layered on `HIP04_ETH`, so parts of `hip04_eth.c` compile differently under `CONFIG_HI13X1_GMAC`; HNS3 is split into framework and clients.
