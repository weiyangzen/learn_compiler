# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/pci_mcu.c

Source group: `group-002842-1daadb194b67`
Grouped report: `Docs/researches/groups/group-002842-1daadb194b67_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/pci_mcu.c`
Purpose: PCIe-specific MCU message send path and MCU subsystem initialization.

Important symbols/configuration: `mt7925_mcu_send_message()` wraps `mt7925_mcu_fill_message()`, sets MCU timeout to `3 * HZ`, and routes firmware scatter downloads to `MT_MCUQ_FWDL` otherwise to `MT_MCUQ_WM`. `mt7925e_mcu_init()` installs `mt76_mcu_ops`, toggles PM ownership, disables PCIe L0s, runs firmware, and cleans the FWDL queue.

Dependencies/integration: sits between generic mt76 MCU APIs and MT7925 queue topology; used by PCI hif ops from `pci.c`.

Risks/study notes: queue selection is command-sensitive, so wrong `cmd` encoding would misroute traffic. The init sequence couples transport PM ownership with firmware boot; failures here propagate into probe/reset.
