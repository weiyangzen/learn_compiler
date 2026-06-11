# Research: sources/bpf-next/drivers/dma-buf/dma-fence-array.c

Source group: `group-001257-bc1bc40d1902`
Grouped report: `Docs/researches/groups/group-001257-bc1bc40d1902_research.md`

## `sources/bpf-next/drivers/dma-buf/dma-fence-array.c`
- Purpose: implements a fence container that represents “all” or “any” semantics over multiple underlying fences.
- Key symbols/config: `struct dma_fence_array`, `dma_fence_array_ops`, `dma_fence_array_alloc/init/create()`, `dma_fence_match_context()`, iteration helpers `dma_fence_array_first/next()`.
- Dependencies/integration: depends on core fence callbacks, `irq_work`, and lockdep class rebinding to avoid false recursive-lock reports.
- Risks/study notes: pending error propagation uses sentinel `PENDING_ERROR`; signaling completion is deferred through `irq_work` so callback context stays safe. The init path explicitly warns if callers try to nest fence containers instead of flattening them.
