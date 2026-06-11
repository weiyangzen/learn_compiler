# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/skeleton.c

Source group: `group-004585-dc1c0ba38155`
Grouped report: `Docs/researches/groups/group-004585-dc1c0ba38155_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/skeleton.c`
- Purpose: broad validation of libbpf-generated skeleton behavior, including mmap-backed sections, dynamic data sections, kconfig externs, read-mostly data, and embedded ELF bytes access.
- Important symbols/configuration: exercises `test_skeleton__open/load/attach/destroy`, reads `.bss`, `.data`, `.rodata`, `.data.dyn`, `.rodata.dyn`, `kconfig`, and `data_read_mostly`; checks `test_skeleton__elf_bytes()`.
- Dependencies: generated `test_skeleton.skel.h`, libbpf map metadata APIs, `mmap`, and a tracepoint-triggering `usleep(1)`.
- Integration role: canonical selftest for skeleton codegen/runtime semantics rather than any single BPF helper.
- Risks: dense test with many orthogonal checks; failures may indicate skeleton codegen, map flags, extern resolution, mmap behavior, or BPF logic.
- Study notes: this is one of the best reference files for how libbpf surfaces section-backed globals through skeleton structs.
