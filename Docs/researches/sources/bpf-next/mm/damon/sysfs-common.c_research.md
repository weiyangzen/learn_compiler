# Research: sources/bpf-next/mm/damon/sysfs-common.c

Source group: `group-003996-d3ee67334751`
Grouped report: `Docs/researches/groups/group-003996-d3ee67334751_research.md`

## `sources/bpf-next/mm/damon/sysfs-common.c`
- Purpose: shared sysfs plumbing for reusable DAMON kobject types, currently the unsigned-long range directory and the global sysfs mutex.
- Important symbols/config: `DEFINE_MUTEX(damon_sysfs_lock)`, `struct damon_sysfs_ul_range`, `damon_sysfs_ul_range_alloc()`, and `damon_sysfs_ul_range_ktype`.
- Dependencies: generic kobject/sysfs APIs and slab allocators.
- Integration role: foundational helper used by broader sysfs trees in `sysfs.c` and `sysfs-schemes.c`.
- Risks: range values are writable with no local min/max consistency validation; callers must validate semantics later.
- Study notes: this file establishes the recurring pattern used everywhere else: alloc struct, expose simple attributes, free via kobject release.
