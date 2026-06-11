# Research: sources/bpf-next/drivers/comedi/drivers/addi_apci_1032.c

Source group: `group-001200-ce7a3177c5a4`
Grouped report: `Docs/researches/groups/group-001200-ce7a3177c5a4_research.md`

## `sources/bpf-next/drivers/comedi/drivers/addi_apci_1032.c`
- Purpose: PCI driver for ADDI-DATA APCI-1032, modeled as a 32-channel DI subdevice plus an optional async change-of-state interrupt subdevice.
- Key symbols: register map macros `APCI1032_*`, private state `struct apci1032_private`, COS handlers `apci1032_cos_insn_config()`, `apci1032_cos_cmdtest()`, `apci1032_cos_cmd()`, IRQ handler `apci1032_interrupt()`, and `apci1032_reset()`.
- Dependencies: COMEDI PCI glue, AMCC S5933 interrupt status (`amcc_s5933.h`), async buffer/event APIs.
- Integration role: `auto_attach` enables PCI, maps BAR0/1 I/O, optionally requests IRQ, creates subdevice 0 for synchronous DI reads and subdevice 1 for interrupt-driven COS samples via `dev->read_subdev`.
- Risks:
  - COS configuration uses bit-shifted masks without explicit restriction to channels 0-15 beyond board docs.
  - Interrupt path disables/re-enables board interrupt around sampling; behavior depends on hardware latching.
  - If IRQ request fails, COS subdevice is silently disabled (`COMEDI_SUBD_UNUSED`).
