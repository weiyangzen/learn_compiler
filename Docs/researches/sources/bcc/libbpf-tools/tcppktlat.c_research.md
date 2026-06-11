# Research: sources/bcc/libbpf-tools/tcppktlat.c

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/tcppktlat.c`
User-space loader for packet-pickup latency. It parses PID/TID/port/timestamp/wide/min-us options, configures rodata, creates a compat ring/perf buffer with `bpf_buffer__new()`, and switches between BTF tracepoints and raw tracepoints with `probe_tp_btf()`. The load error message explicitly documents a dependency on `bpf_get_socket_cookie`, which is the key runtime compatibility risk.
