# Research: sources/bpf-next/drivers/dma-buf/dma-fence-unwrap.c

Source group: `group-001257-bc1bc40d1902`
Grouped report: `Docs/researches/groups/group-001257-bc1bc40d1902_research.md`

## `sources/bpf-next/drivers/dma-buf/dma-fence-unwrap.c`
- Purpose: flattens fence containers (`dma_fence_chain`, `dma_fence_array`) into simple iteration and merge helpers.
- Key symbols/config: `dma_fence_unwrap_first/next()`, `dma_fence_dedup_array()`, `__dma_fence_unwrap_merge()`, `fence_cmp()`.
- Dependencies/integration: depends on chain/array helpers and kernel `sort()`.
- Risks/study notes: merge first scans for unsignaled fences and latest signaled timestamp, then fast-paths zero/one unsignaled fence and otherwise deduplicates by context while keeping the latest seqno. Ownership is subtle: duplicate fences are `dma_fence_put()` during dedup, and merge may return one of the existing fences directly.
