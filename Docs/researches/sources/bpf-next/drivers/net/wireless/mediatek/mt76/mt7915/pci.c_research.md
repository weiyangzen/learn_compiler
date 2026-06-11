# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/pci.c

Source group: `group-002839-9679b648fb32`
Grouped report: `Docs/researches/groups/group-002839-9679b648fb32_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/pci.c`
Purpose: PCI transport entry point for MT7915-family devices, including dual-HIF pairing, BAR mapping setup, IRQ registration, WED-aware probe flow, and driver registration/removal.

Important symbols/configuration: device matching is split between `mt7915_pci_device_table` (main devices `0x7915`, `0x7906`) and `mt7915_hif_device_table` (secondary HIF devices `0x7916`, `0x790a`). Secondary-function tracking uses global `hif_list`, `hif_lock`, and `hif_idx`. Pairing logic is `mt7915_pci_init_hif2()` / `mt7915_pci_get_hif2()`. Main bring-up is `mt7915_pci_probe()`, with secondary-only handling in `mt7915_pci_hif2_probe()`.

Dependencies: relies on MMIO probe/setup from `mmio.c`, WFSYS reset and device registration from elsewhere in the driver, Linux PCI APIs, DMA mask setup, and optional WED attach/detach.

Integration role: this is the OS-facing probe/remove layer for PCI SKUs. It allocates the `mt76` device, initializes MMIO, arranges IRQ delivery, optionally attaches WED, and associates a second HIF function when present before calling `mt7915_register_device()`.

Risks and study notes: the HIF2 pairing model is global and order-sensitive, using a recognition register plus `hif_idx`; that is workable but easy to break in multi-device or unusual probe-order scenarios. There is also a visible refcount/logic smell in `mt7915_pci_probe()`: `mt7915_pci_init_hif2()` is called before `mt7915_mmio_wed_init()`, and then called again if WED is not used, potentially discarding the first returned `hif2` reference. Study this file together with `mmio.c` to understand how PCIe interrupt topology and optional second HIF support are assembled.
