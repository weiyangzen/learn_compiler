# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7996/pci.c

Source group: `group-002844-ae85cbdc5cf0`
Grouped report: `Docs/researches/groups/group-002844-ae85cbdc5cf0_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7996/pci.c`
- Purpose: PCI front-end for probing/removing MT7996-family devices, pairing a primary device with an optional secondary HIF device, setting DMA/IRQ/WED/NPU state, and registering module firmware requirements.
- Important symbols/configuration: separate PCI ID tables for primary devices (`mt7996_pci_device_table`) and HIF2 devices (`mt7996_hif_device_table`); global `hif_list`, `hif_lock`, and `hif_idx` implement discovery/matching of the auxiliary HIF device via `MT_PCIE_RECOG_ID`.
- Probe flow: `mt7996_pci_probe()` enables PCI, maps BAR0, sets DMA masks, disables ASPM, diverts secondary-HIF IDs to `mt7996_pci_hif2_probe()`, otherwise creates the MMIO device via `mt7996_mmio_probe()`, resets WFSYS, binds HIF2 if present, initializes NPU/WED/IRQs, enables PCIe MAC interrupt master switches, and finally calls `mt7996_register_device()`.
- Integration role: bridges Linux PCI core to the internal MMIO/MCU/mac80211 stack. It is responsible for ordering: BAR mapping before MMIO init, WFSYS reset before registration, WED/IRQ setup before device registration, and releasing HIF2 references on remove.
- Risks: dual-HIF matching is stateful and global. The secondary function is found by writing a recognition ID into the primary BAR and scanning a shared list, so probe ordering matters. Error paths are nontrivial because they must detach WED, free IRQ vectors, drop device refs, and free the `mt76` device in the right order.
- Study notes: read together with `mmio.c`. This file does not implement datapath logic; it assembles the platform pieces and publishes the firmware blob dependencies via `MODULE_FIRMWARE(...)`.
