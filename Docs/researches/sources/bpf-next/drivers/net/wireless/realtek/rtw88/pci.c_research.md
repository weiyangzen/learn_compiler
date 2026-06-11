# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/pci.c

Source group: `group-002882-d97f52f08d16`
Grouped report: `Docs/researches/groups/group-002882-d97f52f08d16_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/pci.c`
- Purpose: PCIe HCI backend implementing register access, DMA ring allocation, TX/RX descriptor handling, interrupt/NAPI flow, PCIe link power controls, and probe/remove/shutdown wiring.
- Important config: module params `disable_msi` and `disable_aspm`; DMI quirk table can also force ASPM or deep LPS off on specific platforms.
- Key symbols:
  - MMIO ops `rtw_pci_read8/16/32()` and `rtw_pci_write8/16/32()` back the generic HCI abstraction.
  - Ring lifecycle is handled by `rtw_pci_init_trx_ring()`, `rtw_pci_reset_buf_desc()`, `rtw_pci_free_trx_ring()`, and helpers for TX/RX ring SKB and DMA teardown.
  - TX path is `rtw_pci_tx_write_data()` plus queue-specific wrappers for reserved pages and H2C; descriptors are prepared, DMA-mapped, queued, and later completed in `rtw_pci_tx_isr()`.
  - RX path uses a persistent DMA buffer ring, with work pulled in `rtw_pci_rx_napi()` after `rtw_pci_rx_isr()` schedules NAPI.
  - Interrupt flow is split between top-half `rtw_pci_interrupt_handler()` that masks interrupts and threaded handler `rtw_pci_interrupt_threadfn()` that recognizes HISR bits, runs TX completions, schedules RX, and re-enables interrupts.
  - Power/link management includes `rtw_pci_deep_ps()`, `rtw_pci_link_ps()`, `rtw_pci_clkreq_set()`, and `rtw_pci_aspm_set()`, tying firmware power-save state to PCIe ASPM/CLKREQ behavior.
  - Probe path `rtw_pci_probe()` allocates `ieee80211_hw`, initializes core state, claims PCI, maps MMIO, sets up NAPI, parses chip/efuse info, registers hw, and requests IRQ.
- Dependencies/integration: plugs into `struct rtw_hci_ops`; depends on core TX/RX/FW/PS/MAC helpers from other files and on PCI kernel APIs, NAPI, DMA mapping, and mac80211 queue control.
- Risks:
  - RX descriptors store DMA addresses in `skb->cb`; any future reuse of `cb` before remap would corrupt teardown/remap logic.
  - Descriptor ownership and ring indices are timing-sensitive; bugs in `wp/rp` updates can stall queues or double-free DMA-mapped SKBs.
  - Interrupt masking/unmasking and NAPI completion are coupled; incorrect `exclude_rx` handling could lose MSI edges or leave RX polling stuck.
  - ASPM/CLKREQ control touches DBI/MDIO registers directly and is guarded by host capability plus quirks; platform-specific regressions are plausible.
- Study notes: the clean entry points are `rtw_pci_probe()`, `rtw_pci_start()/stop()`, `rtw_pci_tx_write()`, and `rtw_pci_rx_napi()`. Those show how the generic core is bound to PCIe transport.
