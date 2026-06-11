# Research: sources/bpf-next/net/sched/cls_u32.c

Source group: `group-004131-b1da84809764`
Grouped report: `Docs/researches/groups/group-004131-b1da84809764_research.md`

## `sources/bpf-next/net/sched/cls_u32.c`
Purpose: universal `u32` classifier implementing programmable multi-level hash tables of key nodes, with optional mark matching, performance counters, class binding, and hardware offload of both hash nodes and key nodes.

Important symbols/configuration: `tc_u_hnode` is a hash table with `divisor`, per-table handle space, refcount, and bucket array; `tc_u_knode` is a rule node containing selector `tc_u32_sel`, next/down links, actions, flags, and optional perf/mark state; `tc_u_common` shares non-root tables across classifiers bound to the same block/qdisc. Feature switches: `CONFIG_CLS_U32_PERF` adds counters, `CONFIG_CLS_U32_MARK` adds mark prefiltering.

Dependencies: tc core, IDRs for handle allocation, RCU + RTNL lifetime management, per-CPU stats, skb header access helpers, and `TC_SETUP_CLSU32` offload callbacks.

Integration role: `u32_classify()` walks hash tables depth-first with a local stack, evaluates `tc_u32_key` selectors, supports variable offsets and linked tables, and executes actions on terminal nodes. `u32_change()` creates hash tables (`TCA_U32_DIVISOR`), creates/replaces key nodes, validates selector blobs, and syncs to hardware. Shared state is initialized in `u32_init()` via `tc_u_common_find()`.

Risks: this file is handle-encoding- and lifetime-heavy. Replacements intentionally share perf/stat pointers until RCU cleanup; linked hash tables use explicit refcounts; malformed selector sizes or bad link handles are rejected but still easy to reason about incorrectly. Classification has explicit dead-loop protection with `TC_U32_MAXDEPTH`.

Study notes: start from the data path in `u32_classify()`, then understand handle spaces (`TC_U32_HTID`, `TC_U32_HASH`, `TC_U32_NODE`) and creation paths in `u32_change()`. The offload split between hnodes and knodes is important for ABI/hardware work.
