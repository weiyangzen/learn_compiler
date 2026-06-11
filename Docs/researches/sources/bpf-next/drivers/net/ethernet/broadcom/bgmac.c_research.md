# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bgmac.c

Source group: `group-002400-02c1cf7e3ea3`
Grouped report: `Docs/researches/groups/group-002400-02c1cf7e3ea3_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bgmac.c`
- Common BGMAC Ethernet driver core: DMA descriptor/ring allocation and refill, TX/RX data path, chip reset/init, NAPI/IRQ flow, netdev ops, ethtool stats, PHY adjustment, and reusable probe/suspend/resume helpers shared by BCMA and platform frontends.
- Key symbols are the DMA helpers (`bgmac_dma_*`), chip programming helpers (`bgmac_chip_reset/init/enable`, `bgmac_miiconfig`, `bgmac_mac_speed`), IRQ/NAPI (`bgmac_interrupt`, `bgmac_poll`), `bgmac_enet_probe/remove/suspend/resume`, and the generic alloc/PHY-connect helpers. `feature_flags` from `bgmac.h` control most hardware variation.
- Depends on phylib/fixed PHY, DMA API, NAPI, NVRAM access, DSA awareness, BCMA-style register model via callback ops, and `unimac.h`. Integration role is the real MAC engine used by both `bgmac-bcma.c` and `bgmac-platform.c`.
- Risks/study notes: only queue 0 is used for active TX/RX even though up to 4 TX rings exist; checksum offload is handled in software via `skb_checksum_help()` rather than hardware offload; error paths around DMA mapping and poisoned RX buffers are subtle and worth studying for lifetime correctness.
