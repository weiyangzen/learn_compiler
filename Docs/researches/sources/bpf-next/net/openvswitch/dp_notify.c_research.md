# Research: sources/bpf-next/net/openvswitch/dp_notify.c

Source group: `group-004120-60c7cdacd92e`
Grouped report: `Docs/researches/groups/group-004120-60c7cdacd92e_research.md`

## `sources/bpf-next/net/openvswitch/dp_notify.c`
Purpose: asynchronous cleanup/notification path for vports whose backing netdevices disappear. Important symbols: `dp_device_event()` notifier, `ovs_dp_notify_wq()`, and `dp_detach_port_notify()`. Dependencies/integration: hooks into the global netdevice notifier chain, uses `ovs_netdev_get_vport()`/`ovs_netdev_detach_dev()` for non-internal ports, and emits `OVS_VPORT_CMD_DEL` multicast notifications via `dp_vport_genl_family` before detaching ports from datapaths. Risks/study notes: device unregister is split into immediate low-level detach and deferred workqueue destruction/notification; internal ports are skipped here, so only externally backed vports use this cleanup path.
