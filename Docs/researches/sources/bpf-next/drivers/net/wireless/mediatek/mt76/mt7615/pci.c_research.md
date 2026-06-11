# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/pci.c

Source group: `group-002835-f703c277e84c`
Grouped report: `Docs/researches/groups/group-002835-f703c277e84c_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/pci.c`
- Purpose: implements PCI transport binding for MT7615/MT7663/MT7611, including probe/remove and PCI suspend/resume.
- Important symbols: `mt7615_pci_device_table[]` matches device IDs; `mt7615_pci_probe()` enables BAR0, allocates a single IRQ vector, forces 32-bit DMA, disables ASPM, picks the proper reg map, then delegates to `mt7615_mmio_probe()`.
- Power-management flow: suspend wakes PM if needed, optionally asks firmware to suspend HIF, disables NAPI/tasklet/worker, resets DMA, waits for PDMA idle, optionally enables sleep protection on MT7663, saves PCI power state, and hands control to firmware; resume reverses that and may report PDMA needing reinit.
- Dependencies: tight coupling with shared PM helpers in `mt76_connac_*`, MMIO helpers, and firmware-offload gating from `mt7615.h`.
- Risks: suspend/resume ordering is fragile; `mt7615_pci_suspend()` disables queues/tasklets before full recovery certainty, and restore path must re-enable NAPI and potentially clear HIF suspend correctly.
- Study notes: compare with SDIO/USB suspend code to see how much more state MMIO/PCI must preserve explicitly.
