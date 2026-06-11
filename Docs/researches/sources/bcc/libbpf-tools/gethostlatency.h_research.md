# Research: sources/bcc/libbpf-tools/gethostlatency.h

Source group: `group-000066-476ef6862744`
Grouped report: `Docs/researches/groups/group-000066-476ef6862744_research.md`

## `sources/bcc/libbpf-tools/gethostlatency.h`
Shared perf-event payload definition for resolver latency events. `struct event` carries elapsed time in ns, PID, `comm`, and a fixed-size host buffer. The header is the ABI boundary between BPF producer and user-space consumer, so field order and sizes matter.
