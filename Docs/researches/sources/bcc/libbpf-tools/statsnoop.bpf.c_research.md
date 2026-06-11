# Research: sources/bcc/libbpf-tools/statsnoop.bpf.c

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/statsnoop.bpf.c`
eBPF side of stat-family syscall tracing. It stages syscall arguments in `values` by TID using `probe_entry()`, then emits a filled `struct event` from `probe_return()` for `statfs`, `newstat`, `statx`, `newfstat`, `newfstatat`, and `newlstat`. Integration hinges on the `enum sys_type` and `INVALID_FD` conventions from `statsnoop.h`; risk-wise, the tool only traces the syscall variants explicitly listed, so coverage is intentionally partial and kernel-tracepoint dependent.
