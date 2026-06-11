# Research: sources/bcc/libbpf-tools/biotop.h

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/biotop.h`
- Purpose/role: shared ABI for per-request state and aggregated per-row statistics in biotop.
- Key points: `start_req_t` stores timestamp/data length, `who_t` stores PID/comm, `info_t` is the aggregation key, and `val_t` stores bytes, total microseconds, and I/O count. Study note: `rwflag` is derived from request op bits and is part of the key, so reads and writes aggregate separately.
