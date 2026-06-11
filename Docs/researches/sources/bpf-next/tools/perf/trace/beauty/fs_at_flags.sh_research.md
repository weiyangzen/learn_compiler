# Research: sources/bpf-next/tools/perf/trace/beauty/fs_at_flags.sh

Source group: `group-004541-cd76e1cb68c7`
Grouped report: `Docs/researches/groups/group-004541-cd76e1cb68c7_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/fs_at_flags.sh`
Purpose: generator for the shared `AT_*` bitflag table. It intentionally excludes `AT_EACCESS`, `AT_STATX_SYNC_TYPE`, `AT_HANDLE_*`, and `AT_RENAME_NOREPLACE` because those are aliases, masks, or syscall-specific meanings; risk is that consumers must remember to special-case those exclusions elsewhere.
