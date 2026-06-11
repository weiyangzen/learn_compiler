# Research: sources/bpf-next/tools/mm/slabinfo.c

Source group: `group-004431-51fcb0b10e34`
Grouped report: `Docs/researches/groups/group-004431-51fcb0b10e34_research.md`

## `sources/bpf-next/tools/mm/slabinfo.c`
Comprehensive SLUB sysfs/debugfs inspection and control tool. Important areas: slab/alias models, sysfs readers/writers (`get_obj`, `set_obj`, `read_slab_dir`), presentation/reporting (`slabcache`, `report`, `totals`, `xtotals`), debug-option toggling (`slab_debug`), and manual O(n²) sorting for slabs and aliases. Dependencies: `/sys/kernel/slab` or `/sys/slab`, optional `/sys/kernel/debug/slab/...`, regex filtering, write access for validate/shrink/debug toggles. Risks/study notes: strongly tied to SLUB sysfs file names and formats, some mutations require empty slabs and emit partial failures, sorting is simplistic, and global mutable state makes flow dense but traceable.
