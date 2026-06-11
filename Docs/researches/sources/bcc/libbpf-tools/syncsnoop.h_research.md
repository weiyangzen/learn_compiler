# Research: sources/bcc/libbpf-tools/syncsnoop.h

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/syncsnoop.h`
Shared enum and event ABI for sync tracing. `enum sync_syscalls` reserves sentinel min/max values, and `sys_names[]` is a static parallel table indexed by `event.sys`. Risk: there is no bounds check in `syncsnoop.c` before indexing `sys_names[e.sys]`, so enum drift would surface as bad output.
