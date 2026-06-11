# Research: sources/bpf-next/drivers/net/ethernet/socionext/sni_ave.c

Source group: `group-002652-8120a4ad1868`
Grouped report: `Docs/researches/groups/group-002652-8120a4ad1868_research.md`

## `sources/bpf-next/drivers/net/ethernet/socionext/sni_ave.c`
Purpose: full platform Ethernet MAC driver for Socionext UniPhier AVE, covering probe/remove, MDIO, PHY attach, descriptor-based TX/RX, NAPI, ethtool, PM suspend/resume, and SoC-specific pinmode selection. Important symbols: `struct ave_private`, `struct ave_soc_data`, descriptor helpers (`ave_desc_*`), data path (`ave_rx_receive`, `ave_tx_complete`, `ave_start_xmit`), reset/IRQ logic (`ave_global_reset`, `ave_irq_handler`), and packet-filter programming (`ave_pfsel_*`). Dependencies/integration: Linux netdev, PHYLIB/MDIO, NAPI, DMA mapping, syscon/regmap pinmux control, clocks/resets, DT `phy-mode` and `socionext,syscon-phy-mode`, plus per-SoC `of_match` data choosing 32-bit vs 64-bit descriptor layout and clock/reset names. Risks/study notes: RX ownership is inverted versus TX (`OWN==0` for HW on RX, `OWN==1` for HW on TX), descriptor memory is MMIO-backed not normal RAM, RX buffer headroom/alignment handling is hardware-specific, and several stats fields are updated without `u64_stats` protection except packet/byte counters.
