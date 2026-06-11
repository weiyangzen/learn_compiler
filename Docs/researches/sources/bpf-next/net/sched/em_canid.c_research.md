# Research: sources/bpf-next/net/sched/em_canid.c

Source group: `group-004131-b1da84809764`
Grouped report: `Docs/researches/groups/group-004131-b1da84809764_research.md`

## `sources/bpf-next/net/sched/em_canid.c`
Purpose: ematch module for matching CAN frame identifiers against a set of `struct can_filter` rules.

Important symbols/configuration: `canid_match` stores a bitmap for all 11-bit standard frame IDs plus a packed copy of raw rules for dump and extended-frame matching. `EM_CAN_RULES_MAX` caps configuration size at 500 filters.

Dependencies: CAN core types (`can_frame`, `can_filter`, `CAN_EFF_FLAG`, `CAN_SFF_MASK`), skb linearization via `pskb_may_pull()`, and ematch registration API.

Integration role: `em_canid_change()` validates the raw rules array, partitions EFF rules first and SFF rules second, and precomputes the SFF bitmap via `em_canid_sff_match_add()`. `em_canid_match()` does direct bitmap lookup for SFF frames and linear rule scan for EFF frames. `em_canid_dump()` returns the original rule set layout to user space.

Risks: SFF matching may expand wildcard-like masks into a full 2048-bit bitmap update loop; EFF frames always use linear search; mixed SFF/EFF semantics depend on `CAN_EFF_FLAG` and do not unify equivalent numeric IDs across frame types.

Study notes: the optimization is the main design point: precompute SFF membership, keep EFF raw. The two-copy pass in `em_canid_change()` is worth noting because it shapes both performance and dump behavior.
