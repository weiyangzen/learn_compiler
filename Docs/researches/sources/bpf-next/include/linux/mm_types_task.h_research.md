# Research: sources/bpf-next/include/linux/mm_types_task.h

Source group: `group-003787-b120cf0863d3`
Grouped report: `Docs/researches/groups/group-003787-b120cf0863d3_research.md`

## `sources/bpf-next/include/linux/mm_types_task.h`
- Purpose: MM-related task-embedded support types split out to avoid tighter coupling between scheduler/task headers and full MM internals.
- Important symbols/config:
  - `ALLOC_SPLIT_PTLOCKS` derives whether page-table locks are split from `SPINLOCK_SIZE`.
  - `enum { MM_FILEPAGES ... NR_MM_COUNTERS }` defines resident/swap accounting indices used by `mm_struct.rss_stat`.
  - `struct page_frag` and `struct page_frag_cache` define network/IO page-fragment allocation state, including encoded page pointer, offset, and refcount bias fields sized by `PAGE_SIZE`/word size.
  - `struct tlbflush_unmap_batch` holds arch-batched TLB-unmap state under `CONFIG_ARCH_WANT_BATCHED_UNMAP_TLB_FLUSH`.
  - `struct lazy_mmu_state` tracks nested lazy-MMU enable/pause counters.
- Dependencies/integration:
  - Included by `mm_types.h`; feeds `mm_struct` accounting and page-frag users in networking/storage fast paths.
  - Arch batching depends on `asm/tlbbatch.h`.
- Risks:
  - `page_frag_cache` field widths change with architecture and page size, so binary/layout assumptions outside helpers are unsafe.
  - `NR_MM_COUNTERS` must stay synchronized with comments and external resident-page type tables.
- Study notes:
  - This file is small but layout-sensitive; it exists mainly to keep `task_struct`-adjacent dependencies lighter.
