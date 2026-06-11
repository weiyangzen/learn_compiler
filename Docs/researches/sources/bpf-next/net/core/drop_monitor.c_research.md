# Research: sources/bpf-next/net/core/drop_monitor.c

Source group: `group-004047-d4c5390065c8`
Grouped report: `Docs/researches/groups/group-004047-d4c5390065c8_research.md`

## `sources/bpf-next/net/core/drop_monitor.c`
- Purpose: generic-netlink drop monitor module for software and hardware packet drop reporting, supporting summary mode and packet mode.
- Main state/config: global `trace_state`, `monitor_hw`, `net_dm_alert_mode`, `net_dm_trunc_len`, `net_dm_queue_len`, `dm_hit_limit`, `dm_delay`, `dm_hw_check_delta`; per-CPU state in `per_cpu_dm_data` for either summary SKBs / hardware entry buffers or packet queues.
- Software monitoring path: hooks `kfree_skb` and `napi_poll` tracepoints. Summary mode aggregates drop PCs/counts into a per-CPU netlink message. Packet mode clones dropped SKBs, stores drop reason and PC in `NET_DM_SKB_CB`, and later emits full packet-alert messages.
- Hardware monitoring path: when `CONFIG_NET_DEVLINK` support is present, hooks `devlink_trap_report` tracepoints. Summary mode aggregates trap names/counts; packet mode clones trapped SKBs and deep-copies `devlink_trap_metadata`, including optional flow-action cookies and held input devices.
- Userspace interface: generic netlink family `NET_DM` with config, start/stop, config-get, and stats-get commands. `net_dm_mutex` serializes userspace operations; `pre_doit` / `post_doit` enforce it.
- Integration role: ties together tracepoints, netdevice notifier state (`dev->dm_private` for per-device RX drop delta tracking), and generic netlink multicast delivery to userspace consumers of drop alerts.
- Risks/study notes: heavy concurrency and memory-management surface. Per-CPU timers/work queues must be drained before disabling monitoring; packet mode can drop reports when `drop_queue` exceeds `net_dm_queue_len`, tracked via per-CPU dropped stats. Summary mode stores PCs as raw pointers and rejects architectures with `sizeof(void *) > 8`.
