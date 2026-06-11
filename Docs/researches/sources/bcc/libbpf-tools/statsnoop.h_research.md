# Research: sources/bcc/libbpf-tools/statsnoop.h

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/statsnoop.h`
Shared stat-trace schema. `enum sys_type` identifies which stat-family syscall fired, and `struct event` carries timestamp, PID, type, return value, comm, optional `fd`/`dirfd`, and copied pathname. This header is the ABI contract for both perf output and user-side syscall-name decoding.
