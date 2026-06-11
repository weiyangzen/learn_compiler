# Research: sources/bpf-next/drivers/net/bonding/bond_netlink.c

Source group: `group-002353-97c4e4c57eec`
Grouped report: `Docs/researches/groups/group-002353-97c4e4c57eec_research.md`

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
