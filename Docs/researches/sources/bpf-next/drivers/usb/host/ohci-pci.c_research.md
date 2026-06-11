# Research: sources/bpf-next/drivers/usb/host/ohci-pci.c

Source group: `group-003435-0f437c124afd`
Grouped report: `Docs/researches/groups/group-003435-0f437c124afd_research.md`

## `sources/bpf-next/drivers/usb/host/ohci-pci.c`
- PCI bus glue and quirk layer for generic OHCI PCI devices.
- Important symbols/config: quirk handlers (`ohci_quirk_amd756`, `_ns`, `_zfmicro`, `_toshiba_scc`, `_nec`, `_amd700`, `_loongson`, `_qemu`), quirk table `ohci_pci_quirks[]`, `ohci_pci_reset()`, PCI IDs, and PM resume wrapper `ohci_pci_resume()`.
- Dependencies/integration: uses `pci-quirks.h`, PCI core registration, and generic `usb_hcd_pci_probe/remove/shutdown`; `ohci_pci_reset()` runs quirks before `ohci_setup()`. Risks/study notes: quirks materially change MMIO endianness, register offsets, suspend behavior, interrupt recovery, and AMD prefetch/PLL handling, so this file is central for platform-specific behavioral divergence.
