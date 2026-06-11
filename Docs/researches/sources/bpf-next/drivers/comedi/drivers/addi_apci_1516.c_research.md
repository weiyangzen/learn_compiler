# Research: sources/bpf-next/drivers/comedi/drivers/addi_apci_1516.c

Source group: `group-001200-ce7a3177c5a4`
Grouped report: `Docs/researches/groups/group-001200-ce7a3177c5a4_research.md`

## `sources/bpf-next/drivers/comedi/drivers/addi_apci_1516.c`
- Purpose: compact family driver for APCI-1016/1516/2016 boards with varying DI/DO mix and optional watchdog.
- Key symbols: `apci1516_boardinfo`, `apci1516_boardtypes[]`, DI/DO `insn_bits`, `apci1516_reset()`, watchdog hookup through `addi_watchdog_init()`.
- Dependencies: COMEDI PCI glue and shared watchdog helper.
- Integration role: data-driven `auto_attach` selects channel counts from PCI ID context, allocates exactly 3 subdevices (DI, DO, watchdog) and marks absent features as `COMEDI_SUBD_UNUSED`.
- Risks: reset clears outputs only when watchdog-equipped; DIO width is board-specific, so callers must use the correct PCI ID-derived layout.
