# Research: sources/bcc/libbpf-tools/mountsnoop.h

Source group: `group-000067-e53338f5d387`
Grouped report: `Docs/researches/groups/group-000067-e53338f5d387_research.md`

## `sources/bcc/libbpf-tools/mountsnoop.h`
- **Purpose:** Shared schema for mount syscall argument capture and emitted events.
- **Important symbols/configuration:** Defines `enum op`, `union sys_arg`, per-thread `struct arg`, and large `struct event` with per-operation unions for `mount`, `umount`, `fsopen`, `fsconfig`, `fsmount`, and `move_mount`.
- **Dependencies/integration/risks:** This header is the ABI between BPF and user space. Large fixed arrays (`PATH_MAX`, `DATA_LEN`) simplify decoding but make each event heavy; any field omission here directly constrains what the printer can show.
