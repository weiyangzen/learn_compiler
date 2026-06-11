# Research: sources/bpf-next/scripts/tracepoint-update.c

Source group: `group-004191-6596a60a354d`
Grouped report: `Docs/researches/groups/group-004191-6596a60a354d_research.md`

## `sources/bpf-next/scripts/tracepoint-update.c`
- Purpose: validates that defined tracepoints are referenced by `__tracepoint_check`, warning about unused tracepoints in ELF objects/modules.
- Important symbols: section globals `check_data_sec` and `tracepoint_data_sec`; `for_each_shdr_str` iterates NUL-separated string sections; `make_trace_array()` builds a sorted lookup set; `process_tracepoints()` finds `__tracepoint_check` and `__tracepoints_strings`.
- Dependencies/integration: depends on `elf-parse.h` and ELF relocatable objects (`ET_REL`). Intended for build-time hygiene over `vmlinux` or modules (`--module` mode).
- Risks/study notes: global section pointers are reused across files, so correctness relies on per-file processing order and section discovery replacing them appropriately. It warns instead of failing for many module cases, so results are advisory.
