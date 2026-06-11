# Research: sources/bpf-next/drivers/net/wireless/ralink/rt2x00/Makefile

Source group: `group-002849-825c475b14aa`
Grouped report: `Docs/researches/groups/group-002849-825c475b14aa_research.md`

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/Makefile`
- Purpose: kbuild object composition for rt2x00 common libraries and chip-specific modules.
- Important symbols/configuration: `rt2x00lib-y` common object list, conditional additions for debugfs/crypto/firmware/LEDs, and module objects like `rt2400pci.o`, `rt2500pci.o`, `rt2800pci.o`.
- Dependencies: Kconfig symbols defined in the adjacent Kconfig.
- Integration role: maps logical library symbols to concrete object files; shared code is emitted as separate modules (`rt2x00lib`, `rt2x00mmio`, `rt2x00pci`, etc.) when configured modularly.
- Risks: build composition is highly config-sensitive; missing library symbols will remove functionality rather than causing compile-time errors inside leaf drivers.
- Study notes: `rt2400pci.c` and `rt2500pci.c` are leaf drivers layered on the common rt2x00 MMIO/PCI libraries.
