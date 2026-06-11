# Research: sources/bpf-next/drivers/net/ethernet/xilinx/ll_temac_main.c

Source group: `group-002675-c6eac9e35df6`
Grouped report: `Docs/researches/groups/group-002675-c6eac9e35df6_research.md`

## `sources/bpf-next/drivers/net/ethernet/xilinx/ll_temac_main.c`
Purpose: full LL TEMAC MAC + LocalLink DMA driver, including register access, DMA ring management, PHY hookup, interrupts, sysfs, and ethtool control.

Important symbols/configuration:
- Indirect access helpers `temac_indirect_*` serialize TEMAC/MDIO register operations and poll `XTE_RDY0_HARD_ACS_RDY_MASK`.
- DMA access can be DCR-based or memory-mapped, with endianness-specific register accessors for both TEMAC and DMA blocks.
- `temac_dma_bd_init()` allocates coherent TX/RX descriptor rings and RX skbs, configures IRQ coalescing, and primes DMA tail/current pointers.
- `temac_device_reset()` resets RX/TX MAC blocks, DMA, descriptor rings, default options, MAC address, and multicast filter state.
- TX path `temac_start_xmit()` supports fragmented skb DMA and optional partial checksum offload through descriptor app fields.
- RX path `ll_temac_recv()` consumes completed descriptors, reconstructs skbs, handles optional RX checksum completion, replenishes RX buffers, and works around DMA stalling when buffers run low via delayed restart work.

Dependencies:
- PHYLIB/OF PHY, DMA mapping APIs, device tree/platform data, sysfs, netdev/ethtool APIs, optional PPC DCR infrastructure.

Integration role:
- Main LL TEMAC platform driver; pairs with `ll_temac_mdio.c` for MDIO registration and uses `temac_local` defined in the header.
- Bridges Xilinx TEMAC MAC registers with a LocalLink DMA engine rather than a generic DMA framework.

Risks:
- Indirect access timeout paths use `WARN_ON` and may continue after failed waits, which can leave register sequencing inconsistent.
- RX replenishment can temporarily run with unallocated descriptors; the delayed restart work is a mitigation for DMA halting on exhausted buffers.
- TX fragment mapping unwind is nontrivial and pointer/index sensitive; this is a high-risk area for regressions.
- Promiscuous/multicast programming writes a very small CAM (`MULTICAST_CAM_TABLE_NUM = 4`) before falling back to promiscuous mode.

Study notes:
- Read together with `ll_temac.h`; the driver is descriptor-centric and lock-sensitive.
- The most distinctive design points are shared indirect-register locking and the explicit DMA halt/restart handling when RX descriptors run dry.
