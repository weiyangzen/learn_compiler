# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/mmap.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/mmap.c`
- Purpose: exhaustive mmap lifecycle test for BPF maps and skeleton `.bss`, including protections, freezing, advanced remapping, and map lifetime while mmapped.
- Important symbols/config: rounds sizes to page boundaries; mmaps `bss` and a data map, validates shared visibility with skeleton memory and raw map syscalls, tests `bpf_map_freeze()` failure/success depending on writable mappings, exercises `mprotect()`, `MAP_FIXED`, unmap/remap patterns, and finally proves map lifetime via `bpf_map_get_fd_by_id()` while an mmap still exists.
- Dependencies/integration: uses `test_mmap.skel.h`, Linux `mmap/mprotect/munmap`, map info syscalls, and an attached BPF program that updates map slots from `.bss`.
- Risks/study notes: dense but high-value reference for map mmap semantics; many assertions are about VM/refcount behavior rather than packet/BPF logic.
