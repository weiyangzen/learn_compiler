# Research: sources/bpf-next/tools/perf/trace/beauty/move_mount.c

Source group: `group-004543-a5a591892617`
Grouped report: `Docs/researches/groups/group-004543-a5a591892617_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/move_mount.c`
Minimal beautifier for `move_mount(2)` flags using a generated `MOVE_MOUNT_*` array and generic flag rendering. It is straightforward integration glue around `strarray__scnprintf_flags`; coverage is only as good as the generated table.
