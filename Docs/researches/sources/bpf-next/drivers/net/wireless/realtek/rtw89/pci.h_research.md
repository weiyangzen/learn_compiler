# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/pci.h

Source group: `group-002896-f9f79e5ee542`
Grouped report: `Docs/researches/groups/group-002896-f9f79e5ee542_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/pci.h`
- Purpose: shared PCIe register map, bitfields, enums, ring/data structure definitions, chip callback interfaces, and inline helpers used by both generic PCI code and BE-specific code.
- Important symbols/configuration: extensive AX/BE register/bit definitions; queue sizing constants such as `RTW89_PCI_TXBD_NUM_MAX`, `RTW89_PCI_RXBD_NUM_MAX`, `RTW89_PCI_TXWD_NUM_MAX`, `RTW89_PCI_RX_BUF_SIZE`; tuning enums for truncation, RXBD mode, tag mode, burst sizes, WD intervals, LBC/io-recovery timers; interrupt-mask mode enum `rtw89_pci_intr_mask_cfg`.
- Core types: `struct rtw89_pci_info` is the per-chip contract carrying register locations, feature flags, DMA layout, interrupt callbacks, LTR/TXADDR/RPP helpers, and quirk tables; `struct rtw89_pci_gen_def` abstracts generation-specific operations; ring structs (`rtw89_pci_tx_ring`, `rtw89_pci_rx_ring`, `rtw89_pci_dma_ring`, `rtw89_pci_tx_wd_ring`) define the driver’s ABI with hardware descriptors and SKB bookkeeping.
- Inline integration helpers: wrappers like `rtw89_chip_config_intr_mask()`, `rtw89_chip_enable_intr()`, `rtw89_pci_ops_mac_pre_init()`, `rtw89_pci_ctrl_txdma_ch()` hide callback dispatch; SKB control-block accessors (`RTW89_PCI_RX_SKB_CB`, `RTW89_PCI_TX_SKB_CB`) encode where PCI-private metadata lives inside Linux networking buffers.
- Dependencies/integration: includes `txrx.h` and references `struct rtw89_dev`, `struct rtw89_rx_desc_info`, `struct rtw89_tx_skb_data`, `struct ieee80211_tx_info`, Linux PCI/DMA/SKB/list primitives, and externally defined chip-specific exports from `pci.c` / `pci_be.c`.
- Risks: many registers have near-duplicate AX/V1/BE forms, so wrong table selection can silently program the wrong block; SKB CB overlays require strict size assumptions; TXBD helper `rtw89_pci_get_next_txbd()` does raw pointer arithmetic on `head + wp`, so correctness relies on descriptor size and prior layout discipline elsewhere.
- Study notes: read this file as the schema for `pci.c`: first the register families, then the per-chip policy object `rtw89_pci_info`, then the descriptor/ring structs, then the inline dispatchers that explain how common code reaches generation-specific implementations.
