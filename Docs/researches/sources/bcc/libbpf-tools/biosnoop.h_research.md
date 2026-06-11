# Research: sources/bcc/libbpf-tools/biosnoop.h

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/biosnoop.h`
- Purpose/role: event ABI for live block-I/O tracing.
- Key points: `struct event` carries comm, latency, queued latency, timestamp, sector, byte length, PID, `cmd_flags`, and packed device ID; `RWBS_LEN` bounds the userspace-rendered flag string. Study note: the raw event carries flags/device numerically, so almost all human meaning is added in userspace formatting.
