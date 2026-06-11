# Research: sources/bpf-next/include/net/l3mdev.h

Source group: `group-003834-3d488ba2ccbd`
Grouped report: `Docs/researches/groups/group-003834-3d488ba2ccbd_research.md`

## `sources/bpf-next/include/net/l3mdev.h`
Defines the L3 master device/VRF API: `l3mdev_ops`, table-lookup registration, flow updating, master-device/table discovery helpers, and receive/output hooks with CONFIG_NET_L3_MASTER_DEV stubs. Dependencies are `dst`, fib rules, flows, and netdevice master/slave relations; integration is through policy routing, VRF table selection, and optional per-master L3 receive/output interception. Risks are mostly semantic: whether a device is master/slave, whether flow flags indicate L3MDEV OIF vs IIF matching, and many helpers return zero/NULL when the feature is disabled; study how `l3mdev_update_flow` and table lookup registration interact with fib rules.
