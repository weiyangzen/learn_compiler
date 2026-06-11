# Research: sources/bpf-next/drivers/net/ethernet/marvell/skge.h

Source group: `group-002545-f4ac04bececc`
Grouped report: `Docs/researches/groups/group-002545-f4ac04bececc_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/skge.h`
Purpose: hardware contract header for the older Marvell/SysKonnect `skge` driver family. It defines PCI/MMIO register maps, descriptor formats, per-device/per-port state structs, and accessor helpers that driver `.c` files use to talk to Yukon/Genesis MAC/PHY blocks.

- Important symbols/configuration: large register/bitfield enums for core CSR blocks (`B0_*`, `B2_*`, `B3_*`), queue/BMU state (`Q_*`, `CSR_*`, `BMU_*`-style descriptor bits), RAM/FIFO control, GMAC/XMAC/PHY register maps, WOL, timers, and LED controls. Data-path ABI structs are `skge_rx_desc`, `skge_tx_desc`, `skge_element`, `skge_ring`, `skge_hw`, and `skge_port`.
- Dependencies: kernel MMIO and DMA facilities are assumed through `readl/readw/readb`, `writel/writew/writeb`, `DEFINE_DMA_UNMAP_*`, `struct pci_dev`, `struct net_device`, `struct sk_buff`, `spinlock_t`, `tasklet_struct`, and `timer_list`. Only `<linux/interrupt.h>` is directly included here; the rest must arrive transitively from users.
- Integration role: this file is effectively the device ABI description. Inline helpers such as `skge_read{8,16,32}()`, `xm_*()`, and `gma_*()` encode register addressing rules for XMAC/GMAC blocks, while macros like `SK_REG`, `SK_XMAC_REG`, `SK_GMAC_REG`, `Q_ADDR`, `RB_ADDR`, and `WOL_REGS` centralize banked register math.
- Risks: correctness depends on exact bit/offset definitions; many fields are chip-family or revision specific, and several enums intentionally reuse bit values for different register contexts. Misusing shared enums across Genesis/Yukon, GMAC/XMAC, or Rx/Tx paths would silently program the wrong hardware behavior. The descriptor structs are also wire-format-like and must stay layout-stable.
- Study notes: read this as a register atlas. The highest-value anchors are `skge_hw`/`skge_port`, the descriptor structs, queue/RAM macros, then the PHY/GMAC/XMAC sections. The inline accessors show how 16-bit register windows are composed into 32-bit values, which is important for later driver code review.
