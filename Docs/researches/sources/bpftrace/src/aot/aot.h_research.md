# Research: sources/bpftrace/src/aot/aot.h

Source group: `group-004687-8d07c87bf02f`
Grouped report: `Docs/researches/groups/group-004687-8d07c87bf02f_research.md`

## `sources/bpftrace/src/aot/aot.h`
Purpose: public AOT interface. Important symbols: `AOT_SHIM_NAME = "bpftrace-aotrt"`, `generate(...)`, `load(...)`. Dependencies/integration: thin boundary between main compiler/runtime code and the AOT serializer/loader implementation. Risks/study notes: API intentionally exposes raw `void *elf` + `size_t`, so correctness relies on caller-managed ELF buffer lifetime and format.
