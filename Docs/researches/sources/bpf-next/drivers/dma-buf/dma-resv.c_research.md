# Research: sources/bpf-next/drivers/dma-buf/dma-resv.c

Source group: `group-001257-bc1bc40d1902`
Grouped report: `Docs/researches/groups/group-001257-bc1bc40d1902_research.md`

## `sources/bpf-next/drivers/dma-buf/dma-resv.c`
- Purpose: implements reservation objects that hold RCU-protected sets of fences with usage classes, plus iteration/copy/wait/query utilities.
- Key symbols/config: `struct dma_resv_list`, `dma_resv_init/fini()`, `dma_resv_reserve_fences()`, `dma_resv_add_fence()`, iterator families, `dma_resv_get_fences()`, `dma_resv_get_singleton()`, `dma_resv_wait_timeout()`, `dma_resv_describe()`.
- Dependencies/integration: tightly coupled to `dma_fence`, `ww_mutex` locking, RCU publication of fence tables, and lockdep priming for MM/shrinker/MMU-notifier interactions.
- Risks/study notes: active unsignaled fences live at the front of the table; signaled fences are pushed to the back during reserve/grow. Writers must reserve space before add. Unlocked iteration can restart if the list changes, and callers are expected to observe `dma_resv_iter_is_restarted()`.
