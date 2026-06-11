# Research: sources/bpf-next/drivers/comedi/drivers/addi_apci_3xxx.c

Source group: `group-001200-ce7a3177c5a4`
Grouped report: `Docs/researches/groups/group-001200-ce7a3177c5a4_research.md`

## `sources/bpf-next/drivers/comedi/drivers/addi_apci_3xxx.c`
- Purpose: umbrella driver for many ADDI APCI-3000/301x/310x/3500 variants, mostly centered on AI plus optional AO, digital I/O, and TTL I/O, with limited async AI support.
- Key symbols: very large `apci3xxx_boardtypes[]` metadata table, AI range tables, `apci3xxx_ai_setup()`, `apci3xxx_ai_ns_to_timer()`, `apci3xxx_ai_cmdtest()/cmd()`, AO write path, DI/DO/TTL DIO handlers, `apci3xxx_reset()`.
- Dependencies: COMEDI PCI, MMIO BAR mapping, IRQ support for one restricted async AI mode, readback helper for AO.
- Integration role: board metadata drives subdevice composition. `auto_attach` maps BAR2/3, optionally requests IRQ, counts required subdevices dynamically, and instantiates only the features present on that board.
- Risks:
  - The async AI path is intentionally incomplete: comments admit hardware supports more scan modes than implemented, and `len_chanlist` is forced to 1 with IRQ support.
  - `apci3xxx_ai_ns_to_timer()` writes `*ns = timer * time_base`; `time_base` is an enum index, not the chosen unit base, so that normalized value looks suspicious.
  - Reset path calls `disable_irq(dev->irq)` / `enable_irq(dev->irq)` unconditionally; behavior when no IRQ was assigned depends on surrounding kernel semantics.
