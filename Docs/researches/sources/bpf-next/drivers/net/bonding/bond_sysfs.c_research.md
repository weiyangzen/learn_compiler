# Research: sources/bpf-next/drivers/net/bonding/bond_sysfs.c

Source group: `group-002354-129974be30df`
Grouped report: `Docs/researches/groups/group-002354-129974be30df_research.md`

## `sources/bpf-next/drivers/net/bonding/bond_sysfs.c`
- Purpose: defines the bond master sysfs control plane, both the global `bonding_masters` file and per-bond `bonding/*` attributes.
- Important symbols: `bonding_store_bonds()` creates/deletes whole bond devices via `+ifname` / `-ifname`; `bonding_sysfs_store_option()` maps attribute names to `bond_option` entries; dozens of `bonding_show_*()` functions expose current values; `bonding_group` aggregates per-bond attributes.
- Dependencies: sysfs/class attribute APIs, net namespace helpers (`bond_net`), RTNL, `bond_opt_get_by_name()`, `bond_opt_tryset_rtnl()`, and bonding device/slave state under RCU.
- Integration role: user-facing configuration frontend layered directly on `bond_options.c`. Attribute names intentionally match option names from the option table so writes can be dispatched generically.
- Risks: show paths often print derived or filtered state rather than raw storage; several attributes exist mainly for compatibility (`use_carrier`, dual aliases `num_grat_arp` / `num_unsol_na`). Writes clone the input buffer and pass it to option-specific parsers, so each option’s string grammar still matters.
- Study notes: this file is mostly glue. The fastest way to understand a sysfs attribute is to locate its `DEVICE_ATTR(...)` here, then jump to the corresponding option setter in `bond_options.c`.
