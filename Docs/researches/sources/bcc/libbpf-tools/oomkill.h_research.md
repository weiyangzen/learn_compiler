# Research: sources/bcc/libbpf-tools/oomkill.h

Source group: `group-000067-e53338f5d387`
Grouped report: `Docs/researches/groups/group-000067-e53338f5d387_research.md`

## `sources/bcc/libbpf-tools/oomkill.h`
- **Purpose:** Shared event ABI for OOM kill tracing.
- **Important symbols/configuration:** `struct data_t` carries triggering PID, victim PID, victim page count, and fixed-size command names.
- **Dependencies/integration/risks:** Tight, stable schema for BPF-to-user transfer. Fixed `TASK_COMM_LEN` truncation applies to both comm fields.
