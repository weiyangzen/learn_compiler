# Research: sources/bpf-next/drivers/comedi/drivers/das08_isa.c

Source group: `group-001204-03d213c133fd`
Grouped report: `Docs/researches/groups/group-001204-03d213c133fd_research.md`

## `sources/bpf-next/drivers/comedi/drivers/das08_isa.c`
- Purpose and integration: ISA/PC-104 transport layer for many DAS08 variants, all funneled into the common DAS08 core.
- Important symbols/configuration: `das08_isa_boards[]` is the real hardware matrix, encoding JR vs non-JR, AI/AO widths, programmable-gain flavor, optional 8255/8254 offsets, and I/O footprint; `das08_isa_attach()` allocates private state, reserves the I/O region, then calls `das08_common_attach()`.
- Risks and study notes: several `iosize` comments are marked “unchecked”; correct board selection matters because range tables, AI encoding, and subdevice layout are all table-driven.
