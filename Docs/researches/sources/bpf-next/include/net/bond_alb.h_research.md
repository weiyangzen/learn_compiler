# Research: sources/bpf-next/include/net/bond_alb.h

Source group: `group-003831-9555e3c924de`
Grouped report: `Docs/researches/groups/group-003831-9555e3c924de_research.md`

## `sources/bpf-next/include/net/bond_alb.h`
Purpose: definitions for bonding adaptive load balancing modes, especially transmit load balancing (TLB) and receive load balancing (RLB).

Important symbols/configuration: rebalance/learning timing constants (`ALB_TIMER_TICKS_PER_SEC`, `BOND_TLB_REBALANCE_INTERVAL`, `RLB_UPDATE_DELAY`, `RLB_PROMISC_TIMEOUT`), hash-table sizes (`TLB_HASH_TABLE_SIZE`, `RLB_HASH_TABLE_SIZE`), per-client structs (`tlb_client_info`, `rlb_client_info`), per-slave bookkeeping (`tlb_slave_info`), and global ALB state (`alb_bond_info`). Exported hooks include `bond_alb_initialize()`, `bond_alb_xmit()`, `bond_alb_monitor()`, and MAC/VLAN helpers.

Dependencies: bonding/slave forward declarations, Ethernet constants, `struct sk_buff`, `struct net_device`, and workqueue APIs through function prototypes.

Integration role: mode-specific balancing layer used by the generic bonding driver for TLB/ALB transmit path selection, RX client tracking, failover handling, and periodic rebalance/ARP-learning behavior.

Risks: client tables are manual hash structures with linked-list indices and replacement-on-collision semantics for RLB. That design is compact but can create stale mappings or update races if locking is wrong. Timing constants are semantically important; comments note some must never be zero.

Study notes: focus on the data structures first. `tx_hashtbl` and `rx_hashtbl` represent the core decision memory for outbound and inbound balancing, and `alb_bond_info` carries the mode’s periodic-control flags/counters.
