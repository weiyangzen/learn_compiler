# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/pci.h

Source group: `group-002882-d97f52f08d16`
Grouped report: `Docs/researches/groups/group-002882-d97f52f08d16_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/pci.h`
- Purpose: PCI transport header containing ring/descriptor layouts, register definitions, interrupt bits, and PCI-private state.
- Important symbols/config:
  - Descriptor/ring sizing constants: `RTK_DEFAULT_TX_DESC_NUM`, `RTK_BEQ_TX_DESC_NUM`, `RTK_MAX_RX_DESC_NUM`, `RTK_PCI_RX_BUF_SIZE`.
  - MMIO register map for DBI/MDIO, descriptor base/index/count registers, interrupt mask/status registers, and PCIe link config bits.
  - `struct rtw_pci_tx_buffer_desc` and `struct rtw_pci_rx_buffer_desc` describe hardware DMA descriptors; `struct rtw_pci_ring`, `rtw_pci_tx_ring`, and `rtw_pci_rx_ring` wrap ring state.
  - `struct rtw_pci` is the PCI-private per-device context: locks, irq masks, NAPI state, TX/RX rings, link usage accounting, and mapped BAR pointer.
- Inline helpers:
  - `avail_desc()` implements the one-slot-empty ring-space rule.
  - `max_num_of_tx_queue()` gives per-queue ring lengths.
  - `rtw_pci_get_tx_data()` overlays driver completion metadata into mac80211 TX status private storage.
  - `get_tx_buffer_desc()` computes descriptor pointer from ring write index.
- Dependencies/integration: includes `main.h`; consumed entirely by `pci.c` and chip-specific PCI drivers that call exported probe/remove helpers.
- Risks:
  - Register definitions are ABI-critical: wrong offsets or bit masks corrupt DMA, IRQ, or link-management programming.
  - `avail_desc()` semantics rely on reserved empty slot; callers must not treat `len` as full usable capacity.
  - `rtw_pci_get_tx_data()` depends on `BUILD_BUG_ON`-verified size staying within mac80211’s `status_driver_data`.
- Study notes: use this header as the transport contract when reading `pci.c`; the most important pieces are ring structs, interrupt bits, and queue-to-register mappings.
