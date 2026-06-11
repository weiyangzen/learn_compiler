# Research: sources/bpf-next/drivers/comedi/drivers/amplc_pc236_common.c

Source group: `group-001201-831725a0fe62`
Grouped report: `Docs/researches/groups/group-001201-831725a0fe62_research.md`

## `sources/bpf-next/drivers/comedi/drivers/amplc_pc236_common.c`
- Common implementation for PC236-style boards: always creates an 8255 DIO subdevice and, if an IRQ is available, a second pseudo-DI interrupt subdevice. Important functions are `pc236_intr_update()`, `pc236_intr_check()`, fixed-trigger `pc236_intr_cmdtest()`, and `pc236_interrupt()` which pushes a zero-valued sample just to wake readers.
- Integration role is to abstract board-specific interrupt wiring behind callbacks while keeping Comedi semantics simple. Risks: the interrupt subdevice carries no payload beyond event occurrence, handler correctness depends on callback-based source clearing when present, and without IRQ the second subdevice is explicitly unused.
