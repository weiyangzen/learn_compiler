# Research: sources/bpf-next/mm/ptdump.c

Source group: `group-004015-8134a4f3a0f8`
Grouped report: `Docs/researches/groups/group-004015-8134a4f3a0f8_research.md`

## `sources/bpf-next/mm/ptdump.c`
- Purpose: generic kernel page-table dump walker and W+X checker plumbing.
- Important symbols/config: per-level callbacks (`ptdump_pgd_entry()` through `ptdump_pte_entry()`), hole handler `ptdump_hole()`, walker ops `ptdump_ops`, public traversal entry `ptdump_walk_pgd()`, and debugfs exposure of `check_wx_pages`.
- Dependencies: `mm_walk`/pagewalk framework, `struct ptdump_state` callback table, debugfs, KASAN early-shadow symbols, and memory hotplug guards (`get_online_mems()`).
- Integration role: reusable traversal backend for architecture-specific page-table dump formatting and W^X validation. It short-circuits KASAN shadow regions to avoid extremely expensive lower-level walks.
- Risks/study notes: semantics are largely delegated to `ptdump_state` callbacks, so understanding actual output/protection interpretation requires the consumer. `ptdump_walk_pgd()` takes `mmap_write_lock(mm)`, which is notable for a read-like inspection path.
