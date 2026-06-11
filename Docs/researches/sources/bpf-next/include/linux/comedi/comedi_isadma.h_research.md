# Research: sources/bpf-next/include/linux/comedi/comedi_isadma.h

Source group: `group-003749-32ab4c95c5e5`
Grouped report: `Docs/researches/groups/group-003749-32ab4c95c5e5_research.md`

## `sources/bpf-next/include/linux/comedi/comedi_isadma.h`
- Purpose: COMEDI helper API for ISA DMA setup and buffer management.
- Important symbols/configuration: `COMEDI_ISADMA_READ/WRITE` abstract DMA modes; `struct comedi_isadma_desc` describes one DMA buffer; `struct comedi_isadma` aggregates descriptors, channels, and device pointer; APIs program/disable/poll DMA, set mode, and allocate/free descriptor sets.
- Dependencies: gated by `CONFIG_ISA_DMA_API`; otherwise all helpers degrade to inert stubs/NULL.
- Integration role: COMEDI ISA drivers can share DMA buffer allocation and controller programming logic rather than open-coding ISA DMA handling.
- Risks: ISA DMA is fragile and highly hardware-dependent; the stubbed disabled-config behavior can hide absent DMA support. Dual-channel support (`chan`/`chan2`) implies some drivers depend on paired DMA flows.
- Study notes: this is transport plumbing for old bus hardware, not COMEDI data-path logic itself.
