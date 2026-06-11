# Research: sources/bpf-next/drivers/net/ethernet/microchip/fdma/fdma_api.c

Source group: `group-002589-3bb7bf3e4667`
Grouped report: `Docs/researches/groups/group-002589-3bb7bf3e4667_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/fdma/fdma_api.c`
- Purpose: Implements reusable descriptor/control-block setup and memory allocation helpers for Microchip Frame DMA engines.
- Important symbols/config: `__fdma_db_add()` and `__fdma_dcb_add()` are the core builders; `fdma_dcbs_init()` prepopulates all DCBs/DBs; `fdma_alloc_coherent()`/`fdma_alloc_phys()` choose DMA-coherent versus plain physical-backed allocation; `fdma_get_size()` and `fdma_get_size_contiguous()` compute required backing size.
- Dependencies: Uses structures/callbacks from `fdma_api.h`, kernel DMA allocators, `virt_to_phys()`, and alignment helpers. It depends on caller-supplied `fdma->ops.dataptr_cb` and `nextptr_cb`.
- Integration role: This is a generic setup layer, not a packet engine by itself. Drivers instantiate `struct fdma`, define address-calculation callbacks, allocate backing memory, then use these helpers to build the hardware-visible DCB/DB ring.
- Risks: `fdma_get_size()` only accounts for DCB storage, while `fdma_get_size_contiguous()` includes DB payload backing; callers must choose correctly. `fdma_alloc_phys()` uses `virt_to_phys()` on `kzalloc()` memory, which is only appropriate for hardware/architectures where that is valid for the intended DMA model. No cache-management or teardown state reset is done here.
- Study notes: Read this together with the header comments on descriptor layout. The split between “generic builder” and “callback-provided address math” is the main design idea.
