# Research: sources/bcc/libbpf-tools/syncsnoop.c

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/syncsnoop.c`
User-space loader/printer for sync syscall events. It disables unsupported syscall tracepoints by name, opens a perf buffer, and prints timestamp/command/syscall name using `sys_names[]` from the shared header. The tool is intentionally minimal; study note: output correctness depends entirely on the enum-to-string order staying synchronized with `syncsnoop.h`.
