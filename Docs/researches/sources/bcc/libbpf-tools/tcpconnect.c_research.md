# Research: sources/bcc/libbpf-tools/tcpconnect.c

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/tcpconnect.c`
User-space loader for `tcpconnect`. It parses PID/UID/port/count/source-port/timestamp/UID-output options, loads CO-RE BTF, configures rodata, then either drains the counting maps once on `SIGINT` or streams perf events. Risks are mostly feature gaps: `--cgroupmap` and `--mntnsmap` are documented but explicitly not implemented, and the count-mode output only prints at shutdown.
