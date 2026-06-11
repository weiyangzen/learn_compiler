# Research: sources/bpf-next/sound/core/isadma.c

Source group: `group-004207-0fe6e008c964`
Grouped report: `Docs/researches/groups/group-004207-0fe6e008c964_research.md`

## `sources/bpf-next/sound/core/isadma.c`
- Purpose: ISA DMA helper wrappers plus a devres-managed DMA request helper.
- Important symbols: `snd_dma_program()`, `snd_dma_disable()`, `snd_dma_pointer()`, `snd_devm_request_dma()`.
- Integration: thin wrappers around legacy ISA DMA API (`claim_dma_lock`, `disable_dma`, `set_dma_*`, `get_dma_residue`, `free_dma`).
- Key behavior: `snd_dma_pointer()` double-reads residue when `isa_dma_bridge_buggy` is set to reduce rollover races and returns the consumed offset within the buffer.
- Risks: only relevant to ISA/legacy hardware; correctness depends on external DMA programming mode and transfer size. Debug build warns if residue exceeds buffer size.
- Study notes: `snd_devm_request_dma()` adds automatic teardown via devres by disabling and freeing the DMA channel on device unbind.
