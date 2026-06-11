# Research: sources/bpf-next/drivers/dma-buf/selftests.h

Source group: `group-001257-bc1bc40d1902`
Grouped report: `Docs/researches/groups/group-001257-bc1bc40d1902_research.md`

## `sources/bpf-next/drivers/dma-buf/selftests.h`
- Purpose: central manifest of top-level DMA-BUF selftests.
- Key symbols/config: `sanitycheck`, `dma_fence`, `dma_fence_chain`, `dma_fence_unwrap`, `dma_resv`.
- Dependencies/integration: consumed multiple times with different macro definitions to generate enums, prototypes, test tables, and module parameters.
- Risks/study notes: order matters; comments state execution is in listed order and `sanitycheck` must remain first.
