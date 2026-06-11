# Research: sources/bcc/libbpf-tools/offcputime.h

Source group: `group-000067-e53338f5d387`
Grouped report: `Docs/researches/groups/group-000067-e53338f5d387_research.md`

## `sources/bcc/libbpf-tools/offcputime.h`
- **Purpose:** Shared key/value schema for off-CPU aggregation maps.
- **Important symbols/configuration:** `struct key_t` combines kernel PID/TGID plus user/kernel stack IDs; `struct val_t` holds accumulated `delta` and task `comm`. `MAX_PID_NR` and `MAX_TID_NR` cap user-provided filter list sizes.
- **Dependencies/integration/risks:** The header defines how BPF aggregation keys are interpreted in user space. Fixed filter array sizes are a user-visible scalability limit.
