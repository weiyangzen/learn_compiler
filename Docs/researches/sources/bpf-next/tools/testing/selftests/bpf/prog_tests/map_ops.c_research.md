# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/map_ops.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/map_ops.c`
- Purpose: validates helper-return semantics for map update/delete, queue/stack push-peek-pop, and map-for-each operations through attached BPF programs.
- Important symbols/config: `setup()` loads/attaches `test_map_ops`, pins `pid` in rodata, and the syscall wrappers (`map_update`, `map_delete`, etc.) serve purely as triggers; `.bss->err` captures helper outcomes such as `-EEXIST`, `-ENOENT`, `-E2BIG`, `-EINVAL`.
- Dependencies/integration: depends on `test_map_ops.skel.h` and multiple syscalls as trace triggers.
- Risks/study notes: host-side logic is intentionally thin; this file documents expected errno surfaces for BPF map helper variants.
