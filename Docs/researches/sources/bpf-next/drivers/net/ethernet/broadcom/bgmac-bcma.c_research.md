# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bgmac-bcma.c

Source group: `group-002400-02c1cf7e3ea3`
Grouped report: `Docs/researches/groups/group-002400-02c1cf7e3ea3_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bgmac-bcma.c`
- BCMA transport/bus binding for the generic BGMAC core: maps BCMA register access into `struct bgmac` ops, discovers MAC/PHY settings from SPROM/DT, sets feature flags by chip revision, registers MDIO when needed, and invokes common `bgmac_enet_probe/remove`.
- Key symbols are the bus op wrappers (`bcma_bgmac_*`), `bcma_phy_connect`, feature selection in `bgmac_probe`, and the `bcma_driver` table for `BCMA_CORE_4706_MAC_GBIT` and `BCMA_CORE_MAC_GBIT`.
- Depends on BCMA/SPROM, DT MAC lookup, the MDIO helper file, and the generic implementation in `bgmac.c`. Integration role is thin platform adaptation: it fills function pointers and feature bits, then hands control to the common driver.
- Risks/study notes: feature selection is heavily chipset/package gated and easy to regress; probe path mixes DT, SPROM, fixed-link fallback, and special BCM4706 common-core access; PCI hosttype is explicitly unsupported.
