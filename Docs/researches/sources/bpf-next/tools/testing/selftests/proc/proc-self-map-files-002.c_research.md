# Research: sources/bpf-next/tools/testing/selftests/proc/proc-self-map-files-002.c

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/proc/proc-self-map-files-002.c`
- Purpose: same pathname parser test as `001`, but stresses minimum-address handling by forcing a low virtual address mapping.
- Important symbols: loops with `MAP_FIXED` from address 0 upward until a low mapping succeeds, then reuses the same `pass()/fail()` matrix.
- Dependencies/integration: depends on `vm.mmap_min_addr` and low-VA mapping policy, plus `/proc/self/map_files`.
- Risks/study notes: failure mode is environmental (`mmap doesn't like you`); behavior varies with LSM/min-addr settings, but once mapping succeeds the parser checks are identical.
