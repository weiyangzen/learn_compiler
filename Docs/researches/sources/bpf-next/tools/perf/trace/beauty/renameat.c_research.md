# Research: sources/bpf-next/tools/perf/trace/beauty/renameat.c

Source group: `group-004543-a5a591892617`
Grouped report: `Docs/researches/groups/group-004543-a5a591892617_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/renameat.c`
Formats `renameat2` flags using the generated `RENAME_*` array and the shared flag printer. It is thin integration glue with minimal logic; correctness mainly depends on the generator and `strarray__scnprintf_flags()` behavior.
