# Research: sources/bpf-next/tools/testing/selftests/mm/map_populate.c

Source group: `group-004635-be85ef8dd4af`
Grouped report: `Docs/researches/groups/group-004635-be85ef8dd4af_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/map_populate.c`
- Purpose/integration: checks that `MAP_PRIVATE | MAP_POPULATE` pre-faults a file mapping without breaking private COW semantics when the parent later changes the shared backing page.
- Key points: `child_f()` remaps the tmpfile privately with `MAP_POPULATE`, `parent_f()` mutates the shared mapping after socket synchronization, and the child asserts it still sees the original `0xdeadbabe`; dependencies are tmpfile-backed file mappings, `socketpair()`, `fork()`, `msync()`, and kselftest; risks/study notes: pass/fail accounting is manually reconstructed across processes via `ksft_cnt`, so this file is as much a harness workaround as a VM test.
