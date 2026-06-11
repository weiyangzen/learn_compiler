# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/pci.h

Source group: `group-002862-56ad2945956c`
Grouped report: `Docs/researches/groups/group-002862-56ad2945956c_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/pci.h`
- Purpose: PCI transport constants, ring/descriptor structs, device IDs, and MMIO helper inlines.
- Important symbols/configuration: queue IDs (`BK_QUEUE`..`HCCA_QUEUE`), ring sizes (`RT_TXDESC_NUM`, `RTL_PCI_MAX_RX_COUNT`, etc.), device-ID macros, `struct rtl_tx_desc` / `rtl_rx_desc` / buffer-desc types, ring structs, `struct rtl_pci`, `struct rtl_pci_priv`, `rtl_pcipriv()` / `rtl_pcidev()` accessors, MMIO helpers `pci_read*_sync` and `pci_write*_async`.
- Dependencies: Linux PCI headers, shared rtlwifi structs (`bt_coexist_info`, `rtl_led_ctl`, `acm_method`), and compile-time descriptor segment constants.
- Integration role: stable shared transport layout consumed by both generic PCI code and per-chip descriptor operations.
- Risks: descriptor format is opaque `u32 dword[]` storage, so correctness depends entirely on matching chip-specific accessors; duplicated device IDs reflect ambiguous hardware detection paths.
- Study notes: queue numbering differs from mac80211 AC numbering; compare with `_rtl_get_hal_qnum()` in `core.c` and `_rtl_mac_to_hwqueue()` in `pci.c`.
