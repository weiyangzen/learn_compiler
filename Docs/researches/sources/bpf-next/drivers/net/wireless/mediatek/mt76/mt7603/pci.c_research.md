# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/pci.c

Source group: `group-002834-8edc24685cab`
Grouped report: `Docs/researches/groups/group-002834-8edc24685cab_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/pci.c`
Purpose: PCI frontend for MT7603, responsible for device enablement, BAR mapping, DMA mask setup, IRQ registration, and handoff into common device registration.

Important symbols/configuration:
- `mt76pci_device_table` only matches MediaTek PCI ID `0x7603`.
- `mt76pci_probe()` allocates `struct mt7603_dev` via `mt76_alloc_device`, initializes MMIO, reads revision from `MT_HW_CHIPID`/`MT_HW_REV`, disables interrupts, requests shared IRQ, then calls `mt7603_register_device()`.
- `mt76pci_remove()` only calls `mt7603_unregister_device()`; resource lifetime is largely devm/pcim managed.

Dependencies:
- Linux PCI core APIs and mt76 allocation/MMIO helpers.
- Common driver ops exposed from `mt7603.h`.

Integration role:
- Thin transport-specific wrapper around common MT7603 logic.
- Publishes `mt7603_pci_driver` for module registration elsewhere.

Risks:
- Failure path manually calls `mt76_free_device`; that assumes `mt7603_register_device` has not fully transferred cleanup responsibility.
- 32-bit DMA mask is hard-coded; platform constraints are explicit.

Study notes:
- Compare this with `soc.c`: both frontends share almost identical bring-up after MMIO mapping.
- Revision logging is an early clue for firmware/eeprom path selection in common code.
