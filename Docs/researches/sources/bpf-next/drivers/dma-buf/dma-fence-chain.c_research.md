# Research: sources/bpf-next/drivers/dma-buf/dma-fence-chain.c

Source group: `group-001257-bc1bc40d1902`
Grouped report: `Docs/researches/groups/group-001257-bc1bc40d1902_research.md`

## `sources/bpf-next/drivers/dma-buf/dma-fence-chain.c`
- Purpose: implements an ordered chain of fences/timeline nodes with garbage collection of completed predecessors.
- Key symbols/config: `dma_fence_chain_walk()`, `dma_fence_chain_find_seqno()`, `dma_fence_chain_ops`, `dma_fence_chain_init()`.
- Dependencies/integration: uses RCU to traverse and replace `prev` links, `irq_work` to rearm signaling, and fence-context/seqno ordering rules.
- Risks/study notes: chain walking may free/compress completed prefix nodes on the fly. `dma_fence_chain_init()` reuses prior context only when sequence ordering is monotonic; otherwise it allocates a new context. The implementation explicitly forbids putting a chain container inside the contained `fence` field.
