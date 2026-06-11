# Research: sources/bpf-next/drivers/infiniband/hw/bnxt_re/qplib_res.c

Source group: `group-001973-36d7250b46ca`
Grouped report: `Docs/researches/groups/group-001973-36d7250b46ca_research.md`

## `sources/bpf-next/drivers/infiniband/hw/bnxt_re/qplib_res.c`
- Purpose: shared resource/memory manager. It allocates multi-level page tables for queues/context tables, manages PD/DPI/SGID/stats resources, and maps the privileged doorbell BAR view.
- Important symbols/configuration: `bnxt_qplib_alloc_init_hwq()` is the central allocator for HW queues and context tables; `__alloc_pbl()` / `__free_pbl()` build page-buffer lists for kernel memory or user UMEM; `bnxt_qplib_alloc_hwctx()` allocates firmware context tables; `bnxt_qplib_alloc_res()` builds runtime PD/DPI/SGID resources; `bnxt_qplib_map_db_bar()` exposes the privileged DB BAR window.
- Dependencies: uses PCI DMA APIs, RDMA UMEM/block iterators, and qplib configuration from `qplib_res.h` plus firmware-related consumers in `qplib_rcfw` and object code. It assumes queue/page-table geometry constants from the HSI and resource headers.
- Integration role: this file underpins nearly every other subsystem. `main.c` uses it for global device resources and context tables; `qplib_fp.c` uses it for per-object HWQs and statically mapped doorbells; `qplib_rcfw.c` depends on its CMDQ/CREQ backing allocations.
- Risks: page-table construction is manual and level-dependent, including special `PTU_PTE_LAST` / `PTU_PTE_NEXT_TO_LAST` markers for queue HWQs. User-UMEM and kernel-backed allocations share code paths but diverge on ownership/freeing. DPI allocation depends on previously discovered BAR offsets; a bad offset or WC/UC mismatch would corrupt doorbell handling. Context table sizes must match firmware expectations exactly.
- Study notes: start with `bnxt_qplib_alloc_init_hwq()` since most other allocators are specialized wrappers around it. Then read PD/DPI allocation and SGID table setup to see what “global” resources exist beyond queues. The code distinguishes queue memory shape, context-table shape, and user memory registration; keep those paths separate while studying.
