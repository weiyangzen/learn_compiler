# Research: sources/bpf-next/net/core/netprio_cgroup.c

Source group: `group-004050-cf5c8ec07820`
Grouped report: `Docs/researches/groups/group-004050-cf5c8ec07820_research.md`

## `sources/bpf-next/net/core/netprio_cgroup.c`
- Purpose: legacy cgroup `net_prio` controller mapping cgroup CSS IDs to per-netdevice priorities and propagating them to socket cgroup metadata.
- Important symbols: `extend_netdev_table()` resizes `dev->priomap`; `netprio_prio()` / `netprio_set_prio()` read/write effective priority; cgroup hooks `cgrp_css_alloc/online/free`, `net_prio_attach()`, and legacy files `prioidx` and `ifpriomap`; `netprio_device_event()` clears priomap on device unregister.
- Dependencies/config: cgroup legacy API, rtnl + RCU, socket/file iteration via `iterate_fd()`, and `sock_cgroup_set_prioidx()`.
- Integration role: gives administrators a per-cgroup, per-interface priority knob reflected into sockets.
- Risks: tied to `css->id` sizing (`NETPRIO_ID_MAX`); only `init_net` devices are iterated for inheritance and display; interface writes parse plain text and take rtnl.
- Study notes: behavior is largely table management plus notifier cleanup; no modern cgroup-v2 interface is visible here.
