# Research: sources/bpf-next/drivers/net/netdevsim/hwstats.c

Source group: `group-002690-6b5b05f9d2fd`
Grouped report: `Docs/researches/groups/group-002690-6b5b05f9d2fd_research.md`

## `sources/bpf-next/drivers/net/netdevsim/hwstats.c`
Implements simulated offloaded hardware stats reporting for tracked netdevices, currently only `NETDEV_OFFLOAD_XSTATS_TYPE_L3`. Core pieces are per-netdev entries `nsim_dev_hwstats_netdev`, a periodic delayed work item that bumps counters, notifier handling for enable/disable/report events, and debugfs commands to enable/disable/fail a device by ifindex. It depends on netdevice notifier/offload-xstats APIs, RTNL, debugfs aux file ops, and integrates as device-level test infrastructure under `nsim_dev_hwstats`. Risks/study notes: locking mixes RTNL with `hwsdev_list_lock`; enable failure is sticky for the next attempt only (`fail_enable` resets after use); reported deltas zero the stored counters.
