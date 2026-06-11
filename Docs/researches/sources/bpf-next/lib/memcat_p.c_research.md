# Research: sources/bpf-next/lib/memcat_p.c

Source group: `group-003978-c094cf751f66`
Grouped report: `Docs/researches/groups/group-003978-c094cf751f66_research.md`

## `sources/bpf-next/lib/memcat_p.c`
- Purpose: concatenate two NULL-terminated pointer arrays into a newly allocated NULL-terminated array.
- Important symbols/configuration: exported `__memcat_p(void **a, void **b)` counts both arrays, allocates `nr` entries with `kmalloc_array()`, then back-fills from the end.
- Dependencies: slab allocation.
- Integration role: generic utility for pointer-vector composition elsewhere in the kernel.
- Risks/study notes: assumes both inputs are valid NULL-terminated arrays; reverse-copy loop is compact but non-obvious on first read.
