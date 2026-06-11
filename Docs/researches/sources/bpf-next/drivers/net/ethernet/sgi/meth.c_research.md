# Research: sources/bpf-next/drivers/net/ethernet/sgi/meth.c

Source group: `group-002649-90fd07225ded`
Grouped report: `Docs/researches/groups/group-002649-90fd07225ded_research.md`

## `sources/bpf-next/drivers/net/ethernet/sgi/meth.c`
- Purpose: SGI O2/MACE Ethernet platform driver, with private DMA rings, PHY probing over MACE MDIO, interrupt-driven RX/TX, timeout/reset handling, and multicast/promisc configuration.
- Important symbols: `struct meth_private` stores TX/RX rings and DMA addresses, `mac_ctrl`/`dma_ctrl`, PHY address, and lock. `meth_reset()`, `meth_open()`, `meth_rx()`, `meth_tx_cleanup()`, and `meth_tx()` are the operational core.
- Dependencies: MACE hardware globals/registers from SGI IP32 headers, DMA mapping APIs, platform IRQs, and definitions in `meth.h`.
- Integration role: manages a fixed-size descriptor-based TX ring and RX FIFO-style DMA ring for the built-in O2 Ethernet block.
- Risks: RX path temporarily disables RX interrupts while draining. TX preparation maps page-backed regions but the visible cleanup path only frees SKBs/rings; whether all DMA mappings are symmetrically unmapped needs auditing, especially in `meth_tx_1page_prepare()` / `meth_tx_2page_prepare()`. Some code/comments indicate historical uncertainty about hardware semantics.
- Study notes: link mode is re-derived from MII advertising/partner registers rather than generic phylib. Multicast filtering uses a 64-bit CRC hash table and switches to accept-all-multicast above `METH_MCF_LIMIT`.
