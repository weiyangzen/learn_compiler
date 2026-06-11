# Research: sources/bpf-next/sound/pci/oxygen/oxygen_lib.c

Source group: `group-004254-03a0d1dd7a7c`
Grouped report: `Docs/researches/groups/group-004254-03a0d1dd7a7c_research.md`

## `sources/bpf-next/sound/pci/oxygen/oxygen_lib.c`
Shared driver core: probe, initialization, interrupt handling, proc dump, suspend/resume, EEPROM recovery, PCIe bridge quirks, and teardown. Important symbols/functions are `oxygen_interrupt`, `oxygen_init`, `oxygen_search_pci_id`, `oxygen_restore_eeprom`, `oxygen_pci_probe`, and the suspend/resume restore bitmaps. It integrates the card-specific `oxygen_model` hooks with ALSA card registration and shared runtime state; key risks are interrupt-mask races, reliance on saved-register replay during resume, and model init occurring before IRQ request but after hardware programming.
