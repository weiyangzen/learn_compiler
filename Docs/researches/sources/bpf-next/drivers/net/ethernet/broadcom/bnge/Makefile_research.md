# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnge/Makefile

Source group: `group-002400-02c1cf7e3ea3`
Grouped report: `Docs/researches/groups/group-002400-02c1cf7e3ea3_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/Makefile`
- Build manifest for the new `CONFIG_BNGE` driver, producing `bng_en.o` from core, HWRM, netdev, tx/rx, link, devlink, auxiliary-device, and resource-management objects.
- Important configuration point is the object list order: `bnge_core.o` anchors PCI probe/remove, while `bnge_auxr.o`, `bnge_devlink.o`, `bnge_ethtool.o`, and others layer features on top.
- Integration role is purely kbuild wiring, but it also documents the intended module decomposition and the visible subsystem boundaries.
- Study note: this subset omits several listed source files, so cross-file understanding of BNGE is partial here.
