# Research: sources/bpf-next/drivers/infiniband/hw/bng_re/bng_res.c

Source group: `group-001971-a737a52e5ce0`
Grouped report: `Docs/researches/groups/group-001971-a737a52e5ce0_research.md`

## `sources/bpf-next/drivers/infiniband/hw/bng_re/bng_res.c`
Purpose: low-level memory/resource allocation helpers for stats contexts, page-based lists (PBLs), and hardware queues (HWQs).

Important symbols/configuration: stats DMA helpers `bng_re_alloc_stats_ctx_mem`, `bng_re_free_stats_ctx_mem`; PBL internals `bng_alloc_pbl`, `bng_free_pbl`; HWQ lifecycle `bng_re_alloc_init_hwq`, `bng_re_free_hwq`.

Dependencies: PCI DMA coherent allocation, `vmalloc`, page-size math/macros, HSI PTE flags like `PTU_PTE_VALID`, `PTU_PTE_LAST`, `PTU_PTE_NEXT_TO_LAST`, and resource/layout constants from `bng_res.h`.

Integration role: backs the firmware channel queues and likely other queue/table resources. `bng_fw.c` uses it to allocate CREQ/CMDQ memory with the correct multi-level page indirection expected by firmware.

Risks: multi-level PBL construction is complex and highly hardware-format-specific; pointer casting when filling PBL/PDE pages is subtle; failure unwinds are manual; queue depth/stride are rounded to powers of two, which can diverge from requested sizes and matters for consumers.

Study notes: `bng_re_alloc_init_hwq()` is the key algorithm here. Read it by the three addressing modes: direct level-0, one-level indirection, two-level indirection. Pair it with `bng_re_get_qe()` from the header to see how software indexes the resulting structure.
