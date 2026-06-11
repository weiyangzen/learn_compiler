# Research: sources/bpf-next/include/linux/sysctl.h

Source group: `group-003817-2272506a7e30`
Grouped report: `Docs/researches/groups/group-003817-2272506a7e30_research.md`

## `sources/bpf-next/include/linux/sysctl.h`
- Purpose: core kernel sysctl infrastructure: ctl table definitions, proc handlers, registration APIs, polling support, and root/set/header structures for the `/proc/sys` tree.
- Important symbols/config: handler typedef `proc_handler`, standard conversion helpers (`proc_dointvec*`, `proc_douintvec*`, etc.), `ctl_table`, `ctl_table_header`, `ctl_dir`, `ctl_table_set`, `ctl_table_root`, and registration macros/APIs. Most dynamic functionality is gated by `CONFIG_SYSCTL`.
- Dependencies/integration: tied to procfs, RCU, rbtree, waitqueues, ownership/permission callbacks, and UAPI sysctl numbering. Subsystems register ctl tables and optionally expose pollable entries via `ctl_table_poll`.
- Risks/study notes: comments explicitly warn that exported sysctl numbers are userspace ABI and must not be renumbered. Dynamic registration uses reference counting/RCU and multiple nested objects, so lifetime and unregister ordering are key areas to study in implementation.
