# Research: sources/bpf-next/net/netfilter/ipvs/ip_vs_dh.c

Source group: `group-004105-ee92248d646c`
Grouped report: `Docs/researches/groups/group-004105-ee92248d646c_research.md`

## `sources/bpf-next/net/netfilter/ipvs/ip_vs_dh.c`
Purpose: Scheduler module implementing destination hashing: map request destination IP to a fixed bucket and pick the corresponding real server.

Important symbols/configuration:
- `struct ip_vs_dh_state` holds a fixed `IP_VS_DH_TAB_SIZE` bucket array; default size is `1 << CONFIG_IP_VS_DH_TAB_BITS`, with fallback 256 buckets.
- `ip_vs_dh_hashkey()` folds IPv4/IPv6 address material into a bucket index.
- `ip_vs_dh_reassign()` repopulates all buckets whenever the destination set changes.
- `ip_vs_dh_schedule()` performs the actual lookup and rejects unavailable, zero-weight, or overloaded destinations.
- Scheduler registration is via `ip_vs_dh_scheduler` with `init_service`, `done_service`, `add_dest`, `del_dest`, and `schedule`.

Dependencies and integration:
- Depends on generic scheduler registration APIs from IPVS core.
- Uses service destination list ordering to assign buckets; no independent balancing metadata exists beyond that list.
- Holds destination references per bucket with RCU publication and explicit `ip_vs_dest_hold()` / `ip_vs_dest_put()`.

Risks:
- Bucket assignment is simple round-robin over the current destination list, not consistent hashing with minimal remap guarantees.
- Every destination change triggers full bucket-table reassignment.
- Behavior depends on destination list order; admin changes may remap large parts of traffic.

Study notes:
- This scheduler is intentionally small; the meaningful behavior is in `ip_vs_dh_reassign()` and the availability checks in `ip_vs_dh_schedule()`.
- Pair it mentally with `cache_bypass` from core comments: if the chosen cache node is dead or overloaded, bypass behavior matters.
