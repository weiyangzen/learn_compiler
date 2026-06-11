# Research: sources/bpf-next/drivers/net/ethernet/freescale/fs_enet/mii-bitbang.c

Source group: `group-002456-cce96acdc367`
Grouped report: `Docs/researches/groups/group-002456-cce96acdc367_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/fs_enet/mii-bitbang.c`
Purpose: MDIO bus driver for CPM2 bit-banged GPIO-style MDIO/MDC lines. Important symbols: `bb_info`, low-level bit twiddlers (`bb_set`, `bb_clr`, `bb_read`), `mdiobb_ops` callbacks, `fs_mii_bitbang_init()`, and `fs_enet_mdio_probe()`. Dependencies/integration: wraps Linux `mdio-bitbang`, pulls register base and pin numbers from DT (`fsl,mdio-pin`, `fsl,mdc-pin`), and builds when `CONFIG_FS_ENET_MDIO_FCC` is enabled. Risks/study notes: code comments explicitly warn about missing cross-user GPIO synchronization; probe sets `phy_mask = ~0`, so PHY discovery depends entirely on DT registration.
