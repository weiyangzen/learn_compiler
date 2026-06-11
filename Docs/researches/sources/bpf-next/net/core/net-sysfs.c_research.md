# Research: sources/bpf-next/net/core/net-sysfs.c

Source group: `group-004049-efe89965231c`
Grouped report: `Docs/researches/groups/group-004049-efe89965231c_research.md`

## `sources/bpf-next/net/core/net-sysfs.c`
- Purpose: sysfs class implementation for network devices plus per-queue sysfs objects and tunables.
- Important symbols/config:
  - Deadlock-aware locking: `sysfs_rtnl_lock()` is the key design point; it breaks kernfs active protection before taking RTNL to avoid unregister/read ABBA deadlocks.
  - Device attributes: macros `NETDEVICE_SHOW_*`; handlers for `carrier`, `speed`, `duplex`, `mtu`, `flags`, `tx_queue_len`, `gro_flush_timeout`, `napi_defer_hard_irqs`, `ifalias`, `group`, `proto_down`, `threaded`, physical-port attrs, statistics group.
  - RX queue sysfs: `rx_queue_*()`, optional RPS controls `rps_cpus` and `rps_flow_cnt`.
  - TX queue sysfs: `netdev_queue_*()`, `traffic_class`, `tx_timeout`, optional XPS controls and BQL group.
  - Device class and namespace integration: `net_class`, `netdev_register_kobject()`, `netdev_unregister_kobject()`, owner changes across netns.
- Dependencies:
  - sysfs/kobject/class APIs, RTNL, per-netns ownership, `netdev_lock`, runtime PM, RPS/XPS/BQL feature configs, OF lookup, namespace ops.
- Integration role: primary sysfs ABI for `/sys/class/net/*` and `/sys/class/net/*/queues/*`; also creates namespace-aware queue kobjects.
- Risks:
  - Queue kobject re-add/remove races are explicitly handled; stale initialized kobjects return `-EAGAIN`.
  - Many stores gate on capabilities, but different handlers use `capable()` vs `ns_capable()`, which matters for namespace behavior.
  - Attribute visibility depends on ops/config (`ethtool_ops`, `ndo_get_phys_port_*`, wireless support, `CONFIG_RPS/XPS/BQL`).
- Study notes:
  - This file is both ABI plumbing and synchronization logic; `sysfs_rtnl_lock()` is the most important implementation detail.
  - Queue ownership propagation matters when moving devices across network namespaces with different owning user namespaces.
