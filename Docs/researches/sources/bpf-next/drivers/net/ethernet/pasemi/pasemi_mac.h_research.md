# Research: sources/bpf-next/drivers/net/ethernet/pasemi/pasemi_mac.h

Source group: `group-002610-726a2bb4d93c`
Grouped report: `Docs/researches/groups/group-002610-726a2bb4d93c_research.md`

## `sources/bpf-next/drivers/net/ethernet/pasemi/pasemi_mac.h`
Purpose: private soft-state and register definition header for the PA Semi MAC driver.

Important symbols/configuration: defines `RX_RING_SIZE`, `TX_RING_SIZE`, `CS_RING_SIZE`, `MAX_CS`, and core structs `pasemi_mac`, `pasemi_mac_{tx,rx,cs}ring`, `pasemi_mac_buffer`. Macros like `TX_DESC`, `RX_DESC`, `CS_DESC`, `RING_USED`, and `RING_AVAIL` encode ring indexing and wraparound assumptions. Register offsets and bitfields under `PAS_MAC_CFG_*` and `PAS_MAC_IPC_CHNL_*` are the ABI between driver and hardware.

Dependencies: requires `struct pasemi_dmachan` from PA Semi DMA headers plus Linux netdev, PHY, timer, and spinlock types.

Integration role: shared contract for `pasemi_mac.c` and `pasemi_mac_ethtool.c`; it centralizes ring layout and MMIO bit definitions that are critical to descriptor programming correctness.

Risks: `RING_AVAIL(ring)` expects a pointer-like argument (`ring->size`) while `RING_USED` expects a pointer too; callers must match that style exactly. `tx_irq_name[10]`/`rx_irq_name[10]` are tight buffers for `"eth%d tx"`-style names.

Study notes: ring sizes are powers of two by design, enabling mask-based wraparound. `pasemi_mac_buffer` doubles as RX skb metadata and TX DMA pointer storage, including overloading `dma` with fragment count in TX cleanup paths.
