# Research: sources/bpf-next/net/core/flow_offload.c

Source group: `group-004048-0d449f8275ac`
Grouped report: `Docs/researches/groups/group-004048-0d449f8275ac_research.md`

## `sources/bpf-next/net/core/flow_offload.c`
Purpose: support library for flow offload rules, match extraction, action/cookie allocation, and block callback lifecycle management for tc/hardware offload. Important symbols: `flow_rule_alloc()` and `offload_action_alloc()` allocate flex-array-backed action lists and prefill `hw_stats` with `FLOW_ACTION_HW_STATS_DONT_CARE`; the `FLOW_DISSECTOR_MATCH` macro backs all `flow_rule_match_*()` helpers by returning typed key/mask pointers into a rule’s match blob; `flow_block_cb_*()` manages callback objects, refcounts, and binding helpers; `flow_indr_dev_*()` maintains indirect device/qdisc offload registration state under `flow_indr_block_lock`. Dependencies/config: uses rtnetlink, qdisc/tc action APIs, list/rhashtable primitives, and `flow_offload.h` data structures. Integration role: bridge between parsed `flow_rule` objects and drivers/offload backends, including indirect block binding and reoffload notification. Risks/study notes: most helpers assume the rule/dissector actually contains the requested key; indirect-device paths rely on careful list bookkeeping and cleanup callbacks, so unregister ordering and refcount correctness matter.
