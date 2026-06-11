# Research: sources/bpf-next/drivers/net/ethernet/atheros/ag71xx.c

Source group: `group-002395-eb3be5e59b59`
Grouped report: `Docs/researches/groups/group-002395-eb3be5e59b59_research.md`

## `sources/bpf-next/drivers/net/ethernet/atheros/ag71xx.c`
- Purpose: full platform MAC driver for Atheros AR71xx/AR9xxx-family SoCs, including MAC/DMA rings, MDIO, phylink, ethtool stats, and NAPI.
- Important symbols: `struct ag71xx`, `struct ag71xx_ring`, `struct ag71xx_dcfg`, SoC match/config tables, phylink callbacks (`ag71xx_mac_config/link_up/link_down`), MDIO helpers, ring alloc/free/refill helpers, `ag71xx_poll()`, `ag71xx_interrupt()`, `ag71xx_probe()`.
- Dependencies: platform/of/of_mdio/of_net, clk/reset APIs, phylink, DMA/coherent allocation, NAPI, and net selftests.
- Integration role: probe maps the MAC MMIO block, infers `mac_idx` from known base addresses, creates/registers an MDIO bus from the DT `mdio` child, builds a phylink instance with SoC-specific supported interfaces, allocates TX/RX rings, and runs the data path via MMIO DMA descriptors plus NAPI.
- Risks: `ag71xx_change_mtu()` only updates `ndev->mtu` and `MAC_MFL`; it does not update `rx_buf_size` or rebuild RX rings, so increasing MTU while running looks unsafe; `ag71xx_mdio_probe()` uses a function-local `static struct mii_bus *mii_bus`, which is unnecessary shared state across probes; MDIO read code waits for not-busy but does not inspect `MII_IND_INVALID`, so bus/PHY absence may not be distinguished cleanly.
- Study notes: AR7100 uses descriptor splitting (`AG71XX_TX_RING_SPLIT`) to avoid DMA/TX issues; `tx_hang_workaround` and `restart_work` are explicit recovery paths for some SoCs; ethtool stat strings are backed directly by MAC counter registers listed in `ag71xx_statistics`.
