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

## `sources/bpf-next/drivers/net/bonding/bond_netlink.c`
Purpose: rtnetlink interface layer for bond devices and bond slaves. It validates netlink attributes, maps them to internal bonding options, serializes bond/slave state back to userspace, and registers the `"bond"` `rtnl_link_ops`.

Important symbols/configuration:
`bond_policy` and `bond_slave_policy` define accepted attributes for master and slave configuration, including timers, ARP/NS targets, failover policy, hashing, 802.3ad parameters, queue IDs, priorities, and broadcast-neighbor behavior. `bond_changelink()` translates each provided attribute into `bond_opt_value` and calls `__bond_opt_set()`. `bond_slave_changelink()` does the same for per-slave settings like `IFLA_BOND_SLAVE_QUEUE_ID`, `PRIO`, and actor port priority. `bond_fill_info()` and `bond_fill_slave_info()` export current state, including active/primary slave ifindices, timers, target lists, per-slave permanent MACs, link failure counts, and 802.3ad aggregator/port state. `bond_link_ops` binds all of this to rtnetlink.

Dependencies:
This file is thin by design and depends on `bond_main.c`/bonding core for actual state changes through `__bond_opt_set()`, `bond_work_init_all()`, `bond_option_active_slave_get_rcu()`, `bond_3ad_get_active_agg_info()`, and slave lookup helpers. It also depends on generic rtnetlink/nla helpers and IPv6 attribute encoding when `CONFIG_IPV6` is enabled.

Integration role:
It is the structured userspace control plane complement to the ioctl path in `bond_main.c`. `bond_newlink()` registers a new bond netdevice, disables carrier, initializes work items, and then applies netlink-supplied options via `bond_changelink()`. `bond_netlink_init()` / `bond_netlink_fini()` register and unregister `bond_link_ops`, enabling `ip link add/set type bond ...` style configuration and state dumps.

Risks:
Attribute ordering matters in `bond_changelink()`: local `miimon` is captured before some ARP validations, so callers relying on multiple simultaneous changes need correct semantics from this sequence. Nested target replacement clears existing ARP/NS targets before re-adding, so partial attribute errors can matter operationally. 802.3ad-only data exposure is conditional and partly capability-gated. Buffer sizing must stay aligned with `bond_get_size()` / `bond_get_slave_size()` and fill functions; any mismatch would surface as netlink serialization failures.

Study notes:
Treat this file as the ABI surface. Compare each `IFLA_BOND_*` or `IFLA_BOND_SLAVE_*` case in `bond_changelink()` / `bond_slave_changelink()` with the corresponding exported field in `bond_fill_info()` / `bond_fill_slave_info()`. The key thing to learn is how netlink attributes are converted into bonding option setters rather than modifying `struct bonding` directly, which keeps policy validation centralized in the core bonding option layer.
