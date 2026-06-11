# Research: sources/bpf-next/drivers/dma-buf/st-dma-fence-chain.c

Source group: `group-001257-bc1bc40d1902`
Grouped report: `Docs/researches/groups/group-001257-bc1bc40d1902_research.md`

## `sources/bpf-next/drivers/dma-buf/st-dma-fence-chain.c`
- Purpose: stress-tests `dma_fence_chain` behavior: seqno lookup, out-of-order completion, signaling propagation, waiting, and racing lookup/signaling.
- Key symbols/config: mock fence cache `slab_fences`, helpers `mock_fence()`, `mock_chain()`, `fence_chains_init/fini()`, top-level `dma_fence_chain()`.
- Dependencies/integration: depends on core fence/chain APIs, kthreads, randomness, and the shared selftest harness.
- Risks/study notes: tests intentionally exercise garbage collection of signaled chain prefixes and concurrent `find_seqno()` access. The race test keeps separate arrays of raw fences and chain heads, making ownership and `dma_fence_put()` ordering worth following closely.
