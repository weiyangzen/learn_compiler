# Research: sources/bpf-next/drivers/net/bonding/bond_options.c

Source group: `group-002354-129974be30df`
Grouped report: `Docs/researches/groups/group-002354-129974be30df_research.md`

## `sources/bpf-next/drivers/net/bonding/bond_options.c`
- Purpose: central option registry and setter layer for the bonding driver. It maps user-visible option names to metadata (`struct bond_option`), parses values, enforces mode/lifecycle constraints, and mutates `bond->params` or related runtime state.
- Important symbols: the `bond_opts[BOND_OPT_LAST]` table is the core manifest; per-option value tables (`bond_mode_tbl`, `bond_xmit_hashtype_tbl`, etc.) define enums/ranges/defaults; `bond_opt_parse()`, `bond_opt_check_deps()`, `__bond_opt_set()`, and `__bond_opt_set_notify()` implement the generic control path.
- Dependencies: tightly coupled to `struct bonding`, `struct bond_params`, slave iteration macros, RTNL locking, workqueues (`mii_work`, `arp_work`), netdevice notifiers, XDP checks, IPv4 ARP target helpers, and optional IPv6 neighbor-solicitation handling behind `CONFIG_IPV6`.
- Integration role: this is the backend for sysfs/netlink-style option changes. `bond_sysfs.c` resolves attribute names to these options, and procfs/readout code reflects many of the same `bond->params` fields.
- Risks: many setters have side effects beyond simple assignment, e.g. mode changes disable incompatible monitoring, delay values are stored as `miimon` multiples, ARP and MII monitoring are mutually exclusive, and some setters depend on device state (`IFF_UP`) or absence of slaves. Raw-value options (`BOND_OPTFLAG_RAWVAL`) bypass normal parsing and rely on ad hoc string formats like `+ifname`, `-ifname`, `ifname:qid`, `+ip`, `-ip`.
- Study notes: read this file as two layers: declarative option metadata first, imperative per-option setter logic second. The dependency flags (`NOSLAVES`, `IFDOWN`, `unsuppmodes`) are the quickest way to understand when each knob is legal.
