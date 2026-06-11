# Research: sources/bpf-next/drivers/comedi/drivers/comedi_isadma.c

Source group: `group-001203-fc8c8c9a8d5e`
Grouped report: `Docs/researches/groups/group-001203-fc8c8c9a8d5e_research.md`

## `sources/bpf-next/drivers/comedi/drivers/comedi_isadma.c`
- Purpose: generic ISA DMA support utilities for Comedi drivers, including channel programming, disable/poll helpers, and coherent buffer allocation for one or two DMA descriptors.
- Important symbols/configuration: exported helpers include `comedi_isadma_program()`, `comedi_isadma_disable()`, `comedi_isadma_disable_on_sample()`, `comedi_isadma_poll()`, `comedi_isadma_set_mode()`, `comedi_isadma_alloc()`, and `comedi_isadma_free()`.
- Dependencies: ISA DMA kernel API (`isa-dma.h`), coherent DMA allocation, Comedi device metadata.
- Integration role: infrastructure for legacy ISA drivers. `comedi_isadma_alloc()` requests DMA channels, sets a 24-bit DMA mask when needed, allocates coherent buffers, and initializes transfer direction in descriptor metadata.
- Risks: ISA DMA is fragile and hardware-specific. `comedi_isadma_disable_on_sample()` relies on short polling loops to avoid stopping on a partial sample and may still stall. Allocation failure path is nontrivial but intentionally funnels through `comedi_isadma_free()`.
- Study notes: the code is utility-grade. Focus on descriptor lifecycle and on why `comedi_isadma_poll()` double-reads residue to handle rollover/bridge quirks.
