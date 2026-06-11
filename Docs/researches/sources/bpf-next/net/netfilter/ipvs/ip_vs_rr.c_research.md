# Research: sources/bpf-next/net/netfilter/ipvs/ip_vs_rr.c

Source group: `group-004106-1f1aaa7d0b9b`
Grouped report: `Docs/researches/groups/group-004106-1f1aaa7d0b9b_research.md`

## `sources/bpf-next/net/netfilter/ipvs/ip_vs_rr.c`
Implements plain round-robin with per-service cursor state stored in `svc->sched_data` as a list pointer. `ip_vs_rr_init_svc` seeds the cursor, `ip_vs_rr_del_dest` repairs it when the current backend is removed, and `ip_vs_rr_schedule` walks the destination list under `sched_lock`, skipping overloaded/quiesced servers and allowing at most two passes. Dependencies are minimal: linked-list destination order and IPVS service lock. Risk is mainly pointer/cursor subtlety when dests are removed concurrently; the file is careful to use the next node to recover a valid predecessor.
