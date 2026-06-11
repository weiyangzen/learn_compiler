# Research: sources/bpf-next/tools/perf/util/unwind-libunwind.c

Source group: `group-004563-d0a530b76582`
Grouped report: `Docs/researches/groups/group-004563-d0a530b76582_research.md`

## `sources/bpf-next/tools/perf/util/unwind-libunwind.c`
Thin dispatch layer selecting the appropriate `unwind_libunwind_ops` based on environment arch and DSO bitness, then forwarding prepare/flush/finish/get-entries calls. Important symbols are weak arch-op pointers and `unwind__prepare_access`. Dependencies are machine env arch strings, DSO type detection, and the ops stored in `maps`. Study note: unsupported arch/bitness combinations degrade quietly after a warning, so missing unwind support may appear as “no frames” rather than hard failure.
