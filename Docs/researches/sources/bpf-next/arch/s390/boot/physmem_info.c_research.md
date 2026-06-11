# Research: sources/bpf-next/arch/s390/boot/physmem_info.c

Source group: `group-000863-f43c2e81d8e3`
Grouped report: `Docs/researches/groups/group-000863-f43c2e81d8e3_research.md`

## `sources/bpf-next/arch/s390/boot/physmem_info.c`
- Purpose: central early physical-memory discovery, reservation, and allocation manager for the decompressor.
- Important symbols: global bootdata `physmem_info`, `physmem_alloc_pos`, `physmem_alloc_ranges`; detection paths `diag500_storage_limit()`, `sclp_early_get_memsize()`, fallback `search_mem_end()`, online-range discovery via `sclp_early_read_storage_info()` / `diag260()`; allocators `physmem_reserve/free`, `physmem_alloc_range`, top-down `physmem_alloc`, and fatal `die_oom()`.
- Dependencies/integration: feeds all later boot code (`startup.c`, `kaslr.c`, `vmem.c`, IPL report save path); intersects reservations with IPL certificates via `ipl_report_certs_intersects()`; depends on SCLP, DIAG instructions, `for_each_physmem_*` macros, boot logging, and sparsemem layout constants.
- Risks/study notes: allocator model mixes single-slot reserved types and chained top-down ranges; correctness depends on reserved-range bookkeeping staying coherent. `__physmem_alloc_range()` searches backward through usable ranges and can fail if alignment/range fragmentation is underestimated.
