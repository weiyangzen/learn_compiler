# Research: sources/bpf-next/drivers/dma-buf/st-dma-resv.c

Source group: `group-001257-bc1bc40d1902`
Grouped report: `Docs/researches/groups/group-001257-bc1bc40d1902_research.md`

## `sources/bpf-next/drivers/dma-buf/st-dma-resv.c`
- Purpose: validates reservation-object locking, signaling visibility, iterator behavior, restart behavior for unlocked iteration, and fence extraction.
- Key symbols/config: shared `fence_lock`, `alloc_fence()`, per-usage tests `test_signaling`, `test_for_each`, `test_for_each_unlocked`, `test_get_fences`, top-level `dma_resv()`.
- Dependencies/integration: exercises `dma_resv_*` APIs across all `enum dma_resv_usage` values using the common selftest harness.
- Risks/study notes: unlocked iteration deliberately corrupts `cursor.fences` once to force restart handling. Tests hold a single external spinlock for all mock fences, which keeps the focus on reservation semantics rather than fence implementation details.
