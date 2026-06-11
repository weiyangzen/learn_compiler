# Research: sources/bpf-next/drivers/net/ethernet/ti/davinci_emac.c

Source group: `group-002667-a5862975ae1d`
Grouped report: `Docs/researches/groups/group-002667-a5862975ae1d_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/davinci_emac.c`
- Purpose: legacy DaVinci EMAC network driver built on CPDMA, PHYLIB, NAPI, and SoC-specific interrupt/control registers.
- Important symbols: `struct emac_priv` holds MAC/DMA/PHY/runtime-PM state; `emac_dev_open()/stop()` perform device lifecycle; `emac_poll()` handles TX/RX/error processing; `emac_dev_xmit()` pushes skb data into CPDMA.
- Configuration: many `EMAC_DEF_*` constants set RX filtering, descriptor counts, queue/channel defaults, minimum packet size, and pacing/coalescing defaults; OF parsing builds `emac_platform_data`.
- Dependencies: `davinci_cpdma`, PHYLIB, OF MDIO/fixed-link helpers, runtime PM, ethtool, platform resources, and SoC-specific control registers.
- Integration role: top-level netdev driver for older TI EMAC hardware. It wires together MAC registers, CPDMA channels, IRQs, PHY management, and multicast/promiscuous filtering.
- Risks: open/rollback/free-IRQ paths are intricate and differ between OF and non-OF cases; TX timeout recovery tears down and restarts only the TX channel; multicast hash programming is software-maintained and sensitive to address-count edge cases.
- Study notes: to understand runtime behavior, follow `probe -> cpdma setup -> ndo_open -> RX buffer prepost -> IRQ/NAPI -> cpdma_chan_process callbacks`. `emac_hw_enable()` is the main MAC register bring-up path.
