# Research: sources/bcc/libbpf-tools/syncsnoop.bpf.c

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/syncsnoop.bpf.c`
Small eBPF program that emits an event on entry to several sync-related syscalls. `__syscall()` centralizes event filling (`comm`, `ts_us`, `sys`) and each tracepoint wrapper just passes a different `enum sync_syscalls` value into it. The role is simple syscall presence tracing only; there is no return-value capture or filtering.
