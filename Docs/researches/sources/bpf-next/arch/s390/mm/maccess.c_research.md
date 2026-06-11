# Research: sources/bpf-next/arch/s390/mm/maccess.c

Source group: `group-000874-26baff038071`
Grouped report: `Docs/researches/groups/group-000874-26baff038071_research.md`

## `sources/bpf-next/arch/s390/mm/maccess.c`
- Purpose: fault-avoiding or DAT-bypassing memory access helpers, including raw kernel writes, “real memory” reads via a remapped helper page, and `/dev/mem` lowcore/prefix translation.
- Important symbols: `__s390_kernel_write()` with `s390_kernel_write_odd()` uses `sturg`; `memcpy_real_iter()` remaps `__memcpy_real_area` through `memcpy_real_ptep`; `xlate_dev_mem_ptr()` creates bounce copies for lowcore/swapped prefix pages.
- Dependencies/config: depends on s390 absolute addressing, lowcore handling, page-table invalidation (`__ptep_ipte`), iter I/O, CPU hotplug iteration, and boot-preserved symbols.
- Integration role: architecture support for safe introspection/modification of protected or real memory paths used by kernel subsystems and `/dev/mem`.
- Risks: `__s390_kernel_write()` serializes globally with a spinlock because it does read-modify-write on aligned 8-byte chunks. `xlate_dev_mem_ptr()` has tricky ownership rules: returned pointer may alias original physical mapping or an allocated bounce page.
- Study notes: `memcpy_real_iter()` only uses a single helper page (`MEMCPY_REAL_SIZE == PAGE_SIZE`) and updates the PTE lazily under `memcpy_real_mutex`.
