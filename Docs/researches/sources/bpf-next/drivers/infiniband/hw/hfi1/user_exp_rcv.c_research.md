# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/user_exp_rcv.c

Source group: `group-001986-ddc6f067156c`
Grouped report: `Docs/researches/groups/group-001986-ddc6f067156c_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/user_exp_rcv.c`
- Purpose: manages userspace expected-receive buffer registration: pinning pages, grouping physically contiguous ranges, programming receive-array/TID entries, tracking them with MMU interval notifiers, and tearing them down on explicit unmap or MMU invalidation.
- Important symbols/configuration: `hfi1_user_exp_rcv_init/free/setup/clear/invalid()`, `find_phys_blocks()`, `program_rcvarray()`, `set_rcvarray_entry()`, `unprogram_rcvarray()`, `tid_rb_invalidate()`, `tid_cover_invalidate()`, and notifier op tables `tid_mn_ops` / `tid_cover_ops`.
- Dependencies: `mmu_rb.h`, `user_exp_rcv.h`, `trace.h`, DMA mapping APIs, page-pinning helpers from `user_pages.c`, expected-receive group/list primitives from included headers, and MMU interval notifier APIs.
- Integration role: provides the userspace-facing expected-receive cache mechanism underneath HFI1 contexts/subcontexts, including per-process limits and event notification of invalidated TIDs.
- Risks/study notes: `set_rcvarray_entry()` DMA-maps `__va(page_to_phys(pages[0]))` for `npages * PAGE_SIZE`, so correctness depends on `find_phys_blocks()` having created truly contiguous page runs and on direct-map accessibility. Setup has a wide partial-success surface: it can pin pages, reserve TID quota, program only some entries, then roll back through `hfi1_user_exp_rcv_clear()`.
