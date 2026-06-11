# Research: sources/bpf-next/drivers/net/ethernet/freescale/fs_enet/mac-fec.c

Source group: `group-002456-cce96acdc367`
Grouped report: `Docs/researches/groups/group-002456-cce96acdc367_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/fs_enet/mac-fec.c`
Purpose: FEC backend for `fs_enet`, covering register setup, multicast hash programming, descriptor activation, interrupt handling, and FEC-specific restart/stop flow. Important symbols: reset helper `whack_reset()`, `restart()` hardware bring-up, multicast hash calculation in `set_multicast_one()`, and `fs_fec_ops`. Dependencies/integration: depends on `fec.h`, optional MPC5121 layout from `fs_enet.h`, and MDIO speed data from `struct fec_info` stored on the attached PHY bus. Risks/study notes: restart assumes `dev->phydev->mdio.bus->priv` is a `fec_info`, stop waits only briefly for graceful transmit halt, and platform differences (`r_hash` vs `r_cntrl`, DMA control vs function code) are compile-time split.
