# Research: sources/bcc/libbpf-tools/tcptracer.c

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/tcptracer.c`
User-space loader/printer for `tcptracer`. It supports PID/UID filters plus optional timestamp/UID output, ensures CO-RE BTF, streams perf-buffer events, and renders event type as `C`/`A`/`X`. Like `tcpconnect`, the documented `--cgroupmap`/`--mntnsmap` options are not implemented and only warn.
