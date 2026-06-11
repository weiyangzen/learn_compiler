# Research: sources/bpf-next/drivers/comedi/drivers/addi_apci_2200.c

Source group: `group-001200-ce7a3177c5a4`
Grouped report: `Docs/researches/groups/group-001200-ce7a3177c5a4_research.md`

## `sources/bpf-next/drivers/comedi/drivers/addi_apci_2200.c`
- Purpose: simple APCI-2200 driver with 8 DI, 16 DO, and a watchdog.
- Key symbols: register macros `APCI2200_*`, DI/DO `insn_bits`, `apci2200_reset()`, watchdog initialization through `addi_watchdog_init()`.
- Dependencies: COMEDI PCI and shared watchdog helper.
- Integration role: straightforward `auto_attach` creating 3 subdevices and resetting outputs/watchdog at attach and detach.
- Risks: no IRQ or async support; state model is purely synchronous register reads/writes.
