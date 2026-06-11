# Research: sources/bcc/libbpf-tools/uprobe_helpers.c

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/uprobe_helpers.c`
User-space helpers for locating binaries/libraries and resolving ELF function offsets for uprobe attachment. It can resolve `/proc/<pid>/exe`, scan `/proc/<pid>/maps` for a loaded library, shell out to `which`, open ELF files, and translate symbol virtual addresses to file offsets. Risks are mostly operational: library lookup is heuristic, `which` introduces shell dependence, and only ELF `STT_FUNC` symbols are considered.
