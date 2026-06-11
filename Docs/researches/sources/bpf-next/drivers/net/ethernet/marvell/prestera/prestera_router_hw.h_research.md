# Research: sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_router_hw.h

Source group: `group-002544-968470bed118`
Grouped report: `Docs/researches/groups/group-002544-968470bed118_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_router_hw.h`
- Purpose: public data model and API for Prestera router HW state.
- Important symbols: `prestera_vr`, `prestera_rif_entry`, `prestera_ip_addr`, `prestera_nh_neigh_key/info`, `prestera_nexthop_group`, `prestera_fib_key/info/node`; `PRESTERA_NHGR_SIZE_MAX` fixes group fanout at 4; `enum prestera_fib_type` defines UC nexthop vs trap vs drop programming.
- Dependencies: relies on driver-private types declared elsewhere such as `struct prestera_switch`, `struct prestera_iface`, and hardware-facing `enum prestera_fib_type` consumers in the `.c` file.
- Integration role: this header is the contract between routing control logic and the HW backend. The nested key structs show what is used for deduplication and hashtable lookup.
- Risks: several comments note obsolete/ambiguous fields (`rif` cookie in neighbor key, nested key structs, `vr_node` in `prestera_fib_info` not used in visible code); mixed logical-vs-hardware identity in structures makes lifetime rules important.
- Study notes: `prestera_nh_neigh_key` deliberately uses `void *rif` as a cookie to separate ARP domains, not as a hardware handle.
