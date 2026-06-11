# Research: sources/bpf-next/drivers/hwtracing/stm/p_sys-t.c

Source group: `group-001905-7bff07b6628d`
Grouped report: `Docs/researches/groups/group-001905-7bff07b6628d_research.md`

## `sources/bpf-next/drivers/hwtracing/stm/p_sys-t.c`
- MIPI SyS-T framing protocol driver with configurable per-policy metadata like GUID, length emission, timestamps, and clock-sync intervals.
- Important symbols: SyS-T enums/macros, `struct sys_t_policy_node`, `struct sys_t_output`, configfs attrs (`uuid`, `do_len`, `ts_interval`, `clocksync_interval`), and `sys_t_write()`/`sys_t_clock_sync()`.
- Dependencies/integration: plugs into STM protocol registry; allocates policy-private state and per-output private state; has special compatibility path for STM ftrace sources using SBD-like framing.
- Risks/study notes: timing-based metadata emission uses jiffies intervals, so output behavior depends on traffic cadence; policy attributes are serialized via configfs subsystem mutex and materially alter on-wire framing.
