# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/pci.c

Source group: `group-002862-56ad2945956c`
Grouped report: `Docs/researches/groups/group-002862-56ad2945956c_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/pci.c`
- Purpose: PCI transport implementation for rtlwifi, including probe/remove, DMA ring setup, IRQ handling, ASPM policy, TX/RX descriptor processing, and bus-specific start/stop hooks.
- Important symbols/configuration: `rtl_pci_probe()/disconnect()/suspend()/resume()`; `rtl_pci_ops`; queue mapping via `_rtl_mac_to_hwqueue()`; TRX ring alloc/free/reset helpers; main IRQ handler `_rtl_pci_interrupt()`; RX path `_rtl_pci_rx_interrupt()`; TX completion `_rtl_pci_tx_isr()`; ASPM helpers `rtl_pci_enable_aspm()/disable_aspm()`.
- Dependencies: Linux PCI/MSI/DMA APIs, mac80211 allocation/registration, `rtl_ops` from core, chip `cfg->ops` for descriptor semantics and hardware init, BT coexist, rfkill, efuse init, and work/tasklet infrastructure.
- Integration role: concrete `intf_ops` backend for all PCIe Realtek variants in this tree. It owns resource lifetime, DMA descriptor ABI, interrupt mode, and bus-specific power quirks.
- Risks: highly concurrency-sensitive mix of IRQ, tasklet, workqueue, and mac80211 callbacks; old vs “new trx flow” doubles many code paths; queue/resource exhaustion paths return skb length rather than a standard errno; hardware quirks are encoded with raw config-space writes and subsystem-ID exceptions.
- Study notes: start from `rtl_pci_probe()` and `rtl_pci_ops`; then inspect ring layout in `pci.h`; finally read `_rtl_pci_interrupt()` together with chip-specific descriptor ops to understand actual packet movement.
