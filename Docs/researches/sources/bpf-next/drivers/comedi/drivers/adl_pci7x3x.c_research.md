# Research: sources/bpf-next/drivers/comedi/drivers/adl_pci7x3x.c

Source group: `group-001200-ce7a3177c5a4`
Grouped report: `Docs/researches/groups/group-001200-ce7a3177c5a4_research.md`

## `sources/bpf-next/drivers/comedi/drivers/adl_pci7x3x.c`
- Purpose: multi-board isolated digital I/O driver for ADLink PCI-723x/743x family, including limited interrupt-driven DI support for PCI-7230.
- Key symbols: board table `adl_pci7x3x_boards[]`, PLX interrupt control constants, IRQ flow `adl_pci7x3x_interrupt()` and `process_irq()`, async cmd handlers `adl_pci7x3x_asy_cmd*()`, DI/DO handlers.
- Dependencies: COMEDI PCI, PLX9052 local interrupt controller (`plx9052.h`), subdevice-private state via `comedi_alloc_spriv()`.
- Integration role: metadata determines how many DI/DO subdevices to create; PCI-7230 also gets two extra 1-channel IRQ subdevices wired to DI channels 0 and 1.
- Risks:
  - Interrupt support is explicitly incomplete for the wider family; only PCI-7230-style IRQ lines are handled.
  - `s->private` is used both as raw register offsets and as typed subdevice-private structs depending on subdevice kind, so reading call sites carefully matters.
  - `dev->read_subdev` is overwritten for each IRQ subdevice during setup; only the last one is retained globally, though actual IRQ processing indexes subdevices directly.
