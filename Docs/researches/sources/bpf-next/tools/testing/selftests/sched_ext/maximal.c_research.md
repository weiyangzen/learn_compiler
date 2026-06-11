# Research: sources/bpf-next/tools/testing/selftests/sched_ext/maximal.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/maximal.c`
Purpose: harness proving the maximal scheduler can load, attach auxiliary programs, and then attach/detach struct_ops successfully. Key detail: disables autoattach on `maximal_ops` map, then calls `maximal__attach()` before later explicit `bpf_map__attach_struct_ops()`. Risks/study notes: useful reference for skeletons containing both struct_ops and non-struct_ops attachables.
