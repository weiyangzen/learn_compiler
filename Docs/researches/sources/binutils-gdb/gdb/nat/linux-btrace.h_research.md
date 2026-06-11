# Research: sources/binutils-gdb/gdb/nat/linux-btrace.h

Source group: `group-000333-478c15ea55de`
Grouped report: `Docs/researches/groups/group-000333-478c15ea55de_research.md`

## `sources/binutils-gdb/gdb/nat/linux-btrace.h`
- Purpose: declares Linux-specific branch-trace state and the target-facing enable/disable/read/config APIs.
- Important symbols/configuration: `perf_event_buffer` and `linux_btrace_target_info`, which extends `btrace_target_info` with perf attributes, file descriptor, mmap header, and trace buffer state.
- Dependencies/integration: includes `btrace-common.h`, `gdb-checked-static-cast.h`, and optionally `<linux/perf_event.h>`; the implementation file casts generic `btrace_target_info *` back to `linux_btrace_target_info *`.
- Risks/study notes: structure members are only present when perf support is compiled in, so callers must respect the same feature guards.
