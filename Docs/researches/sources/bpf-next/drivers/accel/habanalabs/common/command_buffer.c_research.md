# Research: sources/bpf-next/drivers/accel/habanalabs/common/command_buffer.c

Source group: `group-000977-057a1d9d1ad2`
Grouped report: `Docs/researches/groups/group-000977-057a1d9d1ad2_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/common/command_buffer.c`
- Purpose: Habana command-buffer allocation, optional MMU mapping, mmap integration, pooling, handle lifecycle, and related ioctl support.
- Key symbols/config: `cb_map_mem()/cb_unmap_mem()`, `hl_cb_alloc()`, mmap-buffer behavior hooks, `hl_cb_create()/destroy()/info()`, kernel CB helpers, and pool/VA-pool init/fini.
- Dependencies/integration: uses device MMU APIs, coherent DMA allocation, gen_pool-based VA and pool allocators, mmap memory manager callbacks, and per-context ASID state.
- Risks/study notes: latency-sensitive submit path explicitly uses `GFP_ATOMIC` for kernel-context CBs; MMU mapping is unsupported for kernel context; handle destruction is decoupled from actual CB lifetime, so “destroyed while still in use” is an expected state rather than a hard error.
