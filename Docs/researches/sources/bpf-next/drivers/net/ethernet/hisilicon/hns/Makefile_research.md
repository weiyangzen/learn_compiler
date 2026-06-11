# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns/Makefile

Source group: `group-002461-5c1f2d9e0b5a`
Grouped report: `Docs/researches/groups/group-002461-5c1f2d9e0b5a_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns/Makefile`
- Purpose: build map for legacy Hisilicon HNS framework/drivers.
- Important symbols/config: builds `hnae.o` for `CONFIG_HNS`, multi-object `hns_dsaf.o` for `CONFIG_HNS_DSAF`, and `hns_enet_drv.o` for `CONFIG_HNS_ENET`.
- Dependencies/integration: selected from the parent Hisilicon Makefile/Kconfig; exposes the framework/client split within `hns/`.
- Risks/study notes: no implementation here, but it clarifies that DSAF and ENET are layered atop the common HNS framework rather than standalone drivers.
