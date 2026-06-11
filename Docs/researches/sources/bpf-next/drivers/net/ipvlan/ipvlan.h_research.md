# Research: sources/bpf-next/drivers/net/ipvlan/ipvlan.h

Source group: `group-002686-943646f240e1`
Grouped report: `Docs/researches/groups/group-002686-943646f240e1_research.md`

## `sources/bpf-next/drivers/net/ipvlan/ipvlan.h`
- Purpose: primary internal header for ipvlan/ipvtap state, constants, helpers, and cross-file prototypes.
- Important symbols/config: `struct ipvl_dev`, `struct ipvl_port`, `struct ipvl_addr`, and per-CPU stats define the core data model; hash/mac-filter sizing macros drive lookup structures; `IPVL_SKB_CB()` overlays skb control buffer with a tiny tx marker; inline helpers access `rx_handler_data` through correct RCU/RTNL flavor and manipulate `IPVLAN_F_PRIVATE/VEPA`.
- Dependencies/integration: depends on large net/core and netfilter headers, `netns` support, rtnetlink, L3 master support, and optional `CONFIG_IPVLAN_L3S` hooks. Function prototypes show separation between frame handling, tx path, address hash-table management, link creation/deletion, and optional L3S registration.
- Risks: many helpers rely on context discipline (`rcu_dereference`, `_bh`, `rtnl_dereference`); misuse would create hard-to-debug races. `cb[0]` overlay is lightweight but assumes no conflicting skb CB users in the same path.
- Study notes: start with `ipvl_port` ownership and address tables, then the helper trio `ipvlan_port_get_rcu*()`, then the function prototypes to map file responsibilities.
