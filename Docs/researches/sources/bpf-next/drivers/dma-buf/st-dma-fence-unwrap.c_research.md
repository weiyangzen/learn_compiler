# Research: sources/bpf-next/drivers/dma-buf/st-dma-fence-unwrap.c

Source group: `group-001257-bc1bc40d1902`
Grouped report: `Docs/researches/groups/group-001257-bc1bc40d1902_research.md`

## `sources/bpf-next/drivers/dma-buf/st-dma-fence-unwrap.c`
- Purpose: validates fence unwrapping and merge behavior across plain fences, arrays, chains, duplicate contexts, and ordering edge cases.
- Key symbols/config: mock creators `__mock_fence()`, `mock_array()`, `mock_chain()`, top-level `dma_fence_unwrap()`.
- Dependencies/integration: exercises `dma_fence_unwrap_for_each()` and `dma_fence_unwrap_merge()` from the core unwrap code.
- Risks/study notes: many tests consume fence references while iterating, so they double as ownership/lifetime checks. Sequence-number tests verify dedup keeps the later fence per context, not insertion order.
