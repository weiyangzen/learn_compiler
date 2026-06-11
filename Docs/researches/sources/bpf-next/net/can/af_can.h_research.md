# Research: sources/bpf-next/net/can/af_can.h

Source group: `group-004042-c7f63514cc86`
Grouped report: `Docs/researches/groups/group-004042-c7f63514cc86_research.md`

## `sources/bpf-next/net/can/af_can.h`
- Purpose: internal PF_CAN core header for receiver bookkeeping and statistics, plus procfs hooks.
- Important symbols: `struct receiver` is the subscription node used by `af_can.c`; fields include match key (`can_id`, `mask`), callback, caller identity string, optional owning socket, and RCU hook.
- Statistics structures: `struct can_pkg_stats` tracks totals, deltas, and rate snapshots; `struct can_rcv_lists_stats` tracks receive-list population and resets.
- Dependencies: relies on Linux CAN types (`canid_t`, `struct sk_buff`, `struct sock`) and timer/proc support supplied elsewhere.
- Integration role: shared contract between `af_can.c` and proc/stat code (`can_init_proc`, `can_remove_proc`, `can_stat_update`).
- Study notes/risk: layout is intentionally minimal; receiver lifetime depends on RCU and optional socket refs held in core code, not in this header.
