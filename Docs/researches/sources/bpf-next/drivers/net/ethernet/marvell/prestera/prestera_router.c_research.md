# Research: sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_router.c

Source group: `group-002543-3a4bcb7703a1`
Grouped report: `Docs/researches/groups/group-002543-3a4bcb7703a1_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_router.c`
- Purpose: router control-plane integration between kernel FIB/neighbour state and Prestera hardware LPM/nexthop objects, with notifier-driven synchronization and a periodic hardware-state probe loop.
- Important symbols/config: arbiter caches `prestera_kern_neigh_cache` and `prestera_kern_fib_cache` in rhashtables; helpers classify routes as direct vs nexthop for IPv4/IPv6, compute hardware offload/trap/drop intent, and map kernel objects to Prestera `fib_key`, RIF, and nexthop-group keys; `PRESTERA_NH_PROBE_INTERVAL` drives periodic reconciliation.
- Dependencies: Linux inet/fib/neighbour/netevent/notifier infrastructure plus Prestera router hardware layer (`prestera_router_hw.h`) and core helpers like `prestera_fib_node_*`, `prestera_nh_neigh_*`, `prestera_rif_entry_*`.
- Integration role: initialized early in switch bring-up from `prestera_main.c`; registers inetaddr validators, inetaddr notifier, netevent notifier, and FIB notifier, then translates kernel routing/neighbour changes into hardware state and offload flags.
- Risks: code is complex and heavily stateful; IPv6 support is partial in visible logic; route overlap handling is heuristic and explicitly marked TODO for kernel rules/table walking; many paths hold/release kernel refs manually; workqueue-driven notifier processing must stay consistent with RTNL locking and cache destruction.
- Study notes: direct `/32` IPv4 routes are intentionally represented as nexthops to avoid conflict between trap LPM entries and neighbour resolution. Offload feedback is bidirectional: kernel events update hardware, and periodic hardware nexthop state updates can trigger kernel neighbour probes/offload flags.
