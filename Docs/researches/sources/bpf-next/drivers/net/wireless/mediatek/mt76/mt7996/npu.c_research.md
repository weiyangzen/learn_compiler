# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7996/npu.c

Source group: `group-002844-ae85cbdc5cf0`
Grouped report: `Docs/researches/groups/group-002844-ae85cbdc5cf0_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7996/npu.c`
- Purpose: optional Airoha NPU offload integration for RX/TX/RRO plumbing on MT7996-family devices.
- Important symbols/configuration: two separate init paths, `mt7992_npu_txrx_offload_init()` and `mt7996_npu_txrx_offload_init()`, program NPU message channels with PCIe ring addresses and descriptor counts. `__mt7996_npu_hw_init()` sequences offload setup, ring base retrieval, TX descriptor buffer registration, RX event hookup, PCIe address setup, tx-done init, and IRQ enable.
- Dependencies: relies on `linux/soc/airoha/airoha_offload.h` plus the `mt76_npu_*` message helpers and `airoha_npu_wlan_enable_irq()`. It uses queue IDs, ring-base macros, and device helpers from `mt7996.h`/`regs.h`.
- Integration role: complements MMIO/DMA setup by letting the NPU own or mirror certain ring descriptors. `mt7996_npu_hw_init()`, `mt7996_npu_hw_stop()`, and `mt7996_npu_rx_queues_init()` are exported through `mt7996.h`; stubbed out entirely when `CONFIG_MT7996_NPU` is off.
- Risks: very hard-coded channel numbering and offset arithmetic. The MT7996 and MT7992 paths use different NPU channel IDs, descriptor counts, and ring offsets; mistakes here are likely to manifest as silent DMA/ring corruption. This file also assumes specific queue aliases like `MT_RXQ_RRO_BAND*`, `MT_RXQ_MSDU_PAGE_*`, and txfree/main-WA queues line up with firmware/NPU expectations.
- Study notes: compare this file against the RX/TX queue enums and MMIO/WED queue programming. The distinction between “get NPU-provided desc base and write it into host regs” versus “send host PCIe address to NPU” is the key conceptual split.
