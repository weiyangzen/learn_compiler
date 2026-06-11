# Research: sources/bcc/tools/mountsnoop.py

Source group: `group-000080-ef043ae8fb10`
Grouped report: `Docs/researches/groups/group-000080-ef043ae8fb10_research.md`

## `sources/bcc/tools/mountsnoop.py`
- Purpose: traces `mount`, `umount`, and newer mount API syscalls (`fsopen`, `fsconfig`, `fsmount`, `move_mount`) and reconstructs user-readable syscall strings with namespace/process context.
- Important symbols/config: BPF emits multiple event records per syscall (`EVENT_*`) to carry entry metadata, strings, parameter structs, and return value; userspace `print_event` assembles them into per-PID state dictionaries until the return event arrives.
- Dependencies/integration: imports `filter_by_containers()` to inject cgroup/mount-namespace selectors; uses `get_syscall_fnname()` and `ksymname()` to conditionally attach only to syscalls present on the running kernel.
- Risks/study notes: per-PID assembly can misassociate concurrent syscalls from the same thread group if multiple same-PID events overlap; event loss is handled by dropping incomplete calls; string capture is truncated by fixed buffers and may include binary mount data.
