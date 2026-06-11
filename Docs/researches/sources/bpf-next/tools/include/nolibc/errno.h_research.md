# Research: sources/bpf-next/tools/include/nolibc/errno.h

Source group: `group-004420-ce0109cfa5ce`
Grouped report: `Docs/researches/groups/group-004420-ce0109cfa5ce_research.md`

## `sources/bpf-next/tools/include/nolibc/errno.h`
Purpose: errno storage and helpers for nolibc.

Important symbols/configuration: `SET_ERRNO`, weak `errno`, weak `program_invocation_name` and `_short_name`, `MAX_ERRNO`.

Dependencies/integration: wraps `<linux/errno.h>`; many wrappers use `SET_ERRNO`.

Risks/study notes: globals are weak and header-defined; the broader nolibc design notes accept per-translation-unit duplication for tiny programs.
