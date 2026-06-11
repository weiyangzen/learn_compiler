# Research: sources/bpf-next/drivers/comedi/drivers/ni_labpc_cs.c

Source group: `group-001206-9454b852226c`
Grouped report: `Docs/researches/groups/group-001206-9454b852226c_research.md`

## `sources/bpf-next/drivers/comedi/drivers/ni_labpc_cs.c`
Purpose: PCMCIA front-end for the DAQCard-1200, reusing the Lab-PC common implementation. It is analogous to the ISA/PCI wrappers but with PCMCIA resource setup.

Important symbols/configuration: `labpc_cs_boards[]` contains a single `daqcard-1200` descriptor. `labpc_cs_auto_attach()` sets `dev->board_ptr` explicitly so the common attach path can read board capabilities, enables I/O plus IRQ resources, requires `link->irq`, then calls `labpc_common_attach(dev, link->irq, IRQF_SHARED)`.

Dependencies/integration: Depends on `comedi_pcmcia.h` and `ni_labpc.h`. Almost all hardware behavior comes from `ni_labpc_common.c`.

Risks/study notes: The board pointer is manually assigned before calling common attach; omitting that would break feature selection. This wrapper assumes IRQ availability; failure to obtain one aborts attach rather than falling back to instruction-only mode.
