# Research: sources/bpf-next/drivers/comedi/drivers/pcmuio.c

Source group: `group-001212-3973bc61602b`
Grouped report: `Docs/researches/groups/group-001212-3973bc61602b_research.md`

## `sources/bpf-next/drivers/comedi/drivers/pcmuio.c`
Purpose: Comedi ISA/PC-104 DIO driver for Winsystems PCM-UIO48A/96A boards, exposing 24-channel subdevices with per-bit input/output direction and optional edge-trigger IRQ capture on the first 24 lines of each ASIC.

Important symbols/configuration: `pcmuio_board` selects 1 vs 2 ASICs; `pcmuio_private` tracks per-ASIC locks and IRQ state; `pcmuio_write()`/`pcmuio_read()` serialize page-selected register access; `pcmuio_dio_insn_bits()` implements inverted-output semantics; `pcmuio_cmd*()` provide interrupt-driven `COMEDI_SUBD_DIO` command support. Attach uses config options `[0]=iobase`, `[1]=irq1`, `[2]=irq2`.

Dependencies: Linux port I/O (`inb/outb`), IRQ APIs, Comedi core helpers for subdevice allocation, DIO state/config handling, async command validation, and event buffering.

Integration role: Bridges the board’s page-based WS16C48 register model into standard Comedi DIO operations and optional command-driven edge event acquisition. The 96-channel board is modeled as four 24-bit subdevices; IRQ-capable logic is only attached to subdevices 0 and 2.

Risks: Driver comments explicitly say IRQ support is untested. The hardware uses inverted logic for outputs/reads, so state handling is easy to misread. `pcmuio_handle_intr_subdev()` assumes command chanlist mapping is the user-visible bit order, not hardware channel order. Shared IRQ handling across two ASICs is supported but increases race/debug complexity.

Study notes: The main conceptual pieces are page-locked register banking, per-subdevice ASIC/port mapping via `s->index`, and the separation between ordinary DIO instructions and command/interrupt mode.
