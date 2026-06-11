# Research: sources/bcc/libbpf-tools/opensnoop.h

Source group: `group-000067-e53338f5d387`
Grouped report: `Docs/researches/groups/group-000067-e53338f5d387_research.md`

## `sources/bcc/libbpf-tools/opensnoop.h`
- **Purpose:** Shared schema for open syscall argument staging and emitted events.
- **Important symbols/configuration:** Defines `INVALID_UID`, `struct args_t` for entry-time syscall args, and `struct event` containing pid, uid, return code, flags, mode, two caller slots, `comm`, and embedded `struct full_path`.
- **Dependencies/integration/risks:** Depends on `path_helpers.h` for the packed path representation. ABI is richer than older opensnoop variants because it reserves space for caller addresses and reconstructed paths; event size is correspondingly larger.
