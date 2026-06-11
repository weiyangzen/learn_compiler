# Research: sources/bpf-next/drivers/net/ethernet/freescale/fs_enet/mii-fec.c

Source group: `group-002456-cce96acdc367`
Grouped report: `Docs/researches/groups/group-002456-cce96acdc367_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/fs_enet/mii-fec.c`
Purpose: MDIO bus driver using legacy FEC management registers. Important symbols: synchronous read/write helpers `fs_enet_fec_mii_read()` / `fs_enet_fec_mii_write()`, per-bus state `fec_info`, and probe-time clock divider calculation in `fs_enet_mdio_probe()`. Dependencies/integration: uses `fec.h`, optional bus-frequency callback from DT match data, and enables MII mode directly in the FEC block before registering the OF MDIO bus. Risks/study notes: read/write loops busy-wait for `FEC_ENET_MII`, timeout handling is weak on writes (always returns 0), and clock calculation clamps to a 6-bit divider with only a warning/error message if the source clock is too high.
