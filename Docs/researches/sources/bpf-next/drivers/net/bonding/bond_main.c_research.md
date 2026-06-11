# Research: sources/bpf-next/drivers/net/bonding/bond_main.c

Source group: `group-002353-97c4e4c57eec`
Grouped report: `Docs/researches/groups/group-002353-97c4e4c57eec_research.md`

## `sources/bpf-next/drivers/net/bonding/bond_main.c`
Purpose: core Linux bonding driver implementation for bond master devices. It owns module parameters, netdevice lifecycle, slave attach/detach, active-slave selection, transmit policy, link monitoring, ARP/NS validation, XDP/XFRM/netpoll integration, and per-net namespace bond creation/teardown.

Important symbols/configuration:
`bonding_defaults` is populated by `bond_check_params()` from module params such as `mode`, `miimon`, `arp_interval`, `primary`, `fail_over_mac`, `xmit_hash_policy`, `packets_per_slave`, `lp_interval`, `min_links`, and 802.3ad knobs. `bond_setup()` installs `bond_netdev_ops` and `bond_ethtool_ops`, sets feature flags, initializes XFRM support, and marks the device as `IFF_MASTER`. Runtime mode behavior is split across helpers like `bond_change_active_slave()`, `bond_select_active_slave()`, `bond_update_slave_arr()`, `bond_xmit_*()` families, `bond_mii_monitor()`, and `bond_arp_monitor()`. Hashing is centralized in `bond_xmit_hash()` / `__bond_xmit_hash()` with policies including L2, L3/L4, encapsulation-aware, and `VLAN_SRCMAC`.

Dependencies:
This file depends heavily on bonding-private interfaces in `<net/bonding.h>`, 802.3ad helpers in `<net/bond_3ad.h>`, ALB/TLB helpers in `<net/bond_alb.h>`, netdevice APIs, VLAN helpers, flow dissector, XDP, XFRM offload, ethtool, IPv4 ARP, IPv6 neighbor discovery, and per-net registration. Many critical operations assume RTNL or RCU discipline; comments explicitly call out contexts for functions like `bond_ipsec_dev()`, `bond_set_dev_addr()`, and workqueue handlers.

Integration role:
This is the execution engine behind both ioctl and rtnetlink configuration paths. `bond_enslave()` / `__bond_release_one()` connect slave devices into the netdevice stacking model, install RX handlers, propagate MAC/MTU/VLAN/XDP state, and synchronize sysfs/proc/debugfs state. `bond_open()` arms monitoring work and receive probes depending on mode, while `bond_close()` tears them down. `bonding_init()` validates defaults, registers per-net operations and rtnetlink support, precreates up to `max_bonds`, initializes flow dissection keys, and registers the netdevice notifier.

Risks:
The file is concurrency-heavy: RTNL, RCU, workqueues, notifier callbacks, and per-slave state transitions interleave frequently. Error unwinding in `bond_enslave()` is long and mode-dependent, so small edits can easily leak state or leave a slave partially configured. Hash/transmit correctness depends on `usable_slaves` / `all_slaves` arrays being refreshed in the right events. Monitoring logic mixes time-based heuristics with received traffic validation; regressions here can cause flapping or silent failover failures. XDP/XFRM support is conditional and mode-limited, with special cases around unsupported policies and device capabilities.

Study notes:
Read the file in layers: initialization/config (`bond_check_params`, `bond_setup`, `bond_init`), slave lifecycle (`bond_enslave`, release path), failover/selection (`bond_choose_primary_or_current`, `bond_find_best_slave`, `bond_change_active_slave`), monitoring (`bond_mii_monitor`, `bond_activebackup_arp_mon`, `bond_loadbalance_arp_mon`), and datapath (`bond_start_xmit`, hash helpers, broadcast path, XDP path). Pay attention to mode-specific branching: active-backup and 802.3ad get the most special handling, while XOR/broadcast/TLB/ALB mainly diverge in transmit selection and monitoring side effects.
