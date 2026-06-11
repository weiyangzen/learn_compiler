# Research: sources/bpf-next/net/bridge/br.c

Source group: `group-004037-9cd33206c466`
Grouped report: `Docs/researches/groups/group-004037-9cd33206c466_research.md`

## `sources/bpf-next/net/bridge/br.c`
- Purpose: high-level bridge subsystem initialization, notifier handling, bridge boolean option management, and module lifecycle.
- Important symbols: `br_device_event` handles netdevice notifications for bridge masters and bridge ports; `br_switchdev_event` and `br_switchdev_blocking_event` integrate external FDB/offload notifications; `br_boolopt_toggle/get/multi_toggle` expose option plumbing.
- Integration role: registers STP protocol handling, per-net teardown, bridge netfilter core, netdevice/switchdev notifiers, and bridge netlink. `module_init(br_init)` and `module_exit(br_deinit)` bracket subsystem lifetime.
- Bridge option model: user-facing `BR_BOOLOPT_*` values are translated into internal `BROPT_*` bits and sometimes helper calls (`br_multicast_toggle_vlan_snooping`, `br_mst_set_enabled`, `br_fdb_toggle_local_vlan_0`).
- Event handling: reacts to MTU/MAC/name/up-down/carrier/feature changes, VLAN upper events, IGMP resend, and unregister. Several paths notify userspace or recompute bridge state/FDB state.
- Risks/study notes: notifier code interleaves RTNL, RCU, and bridge spinlock domains, so locking assumptions matter. This file is orchestration code; most real work is delegated to helpers in other bridge files.
