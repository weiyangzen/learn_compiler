# Research: sources/bpf-next/net/sched/cls_route.c

Source group: `group-004131-b1da84809764`
Grouped report: `Docs/researches/groups/group-004131-b1da84809764_research.md`

## `sources/bpf-next/net/sched/cls_route.c`
Purpose: `route4` classifier matching route realm/classid information and optionally input interface, organized as per-destination buckets plus a small fast cache.

Important symbols/configuration: `route4_head` owns `fastmap[16]` and `table[257]`; `route4_bucket` has 33 chains for FROM, IIF, and wildcard cases; `route4_filter` carries route key fields, actions, result, and owning bucket. Handle encoding is central: `to_hash()`, `from_hash()`, and `route4_hash_*()` split the 32-bit handle into destination and source/interface selectors.

Dependencies: routing metadata (`skb_dst`, `dst->tclassid`, `inet_iif`), tc actions, RCU + RTNL, and custom fastmap locking.

Integration role: `route4_classify()` checks fastmap first, then searches exact FROM, exact IIF, and wildcard chains, caching non-action outcomes. `route4_change()` constructs handles from netlink `TO`, `FROM`, and `IIF`, creates buckets lazily, and maintains sorted chains. `route4_dump()` reconstructs the ABI fields from encoded handles.

Risks: fastmap uses a global spinlock and coarse invalidation on update/delete; handle construction rules are subtle and easy to misuse; `FROM` and `IIF` are mutually exclusive; caching is disabled when actions return retry/continue semantics.

Study notes: decode the handle format before reading the rest. The matching model becomes clearer once `route4_classify()`, `route4_set_parms()`, and `route4_dump()` are viewed as inverse operations.
