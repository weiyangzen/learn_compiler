# Research: sources/bpf-next/net/sched/cls_matchall.c

Source group: `group-004131-b1da84809764`
Grouped report: `Docs/researches/groups/group-004131-b1da84809764_research.md`

## `sources/bpf-next/net/sched/cls_matchall.c`
Purpose: tc `matchall` classifier that matches every packet once and applies one class/action program, with optional hardware offload and per-CPU hit counters.

Important symbols/configuration: `cls_mall_head` is effectively the single filter object: actions, result, handle, flags, hardware count, per-CPU `tc_matchall_pcnt`, and delete state. `mall_policy` allows `CLASSID` and `FLAGS`.

Dependencies: tc action APIs, per-CPU allocation, offload callbacks via `TC_SETUP_CLSMATCHALL`, RCU work for deferred destruction, and standard tc binding helpers.

Integration role: `mall_classify()` always matches unless `skip_sw` is set, increments per-CPU hits, and executes actions. `mall_change()` only allows one instance per proto, validates flags/actions, optionally binds a class, and pushes it to hardware. `mall_reoffload()` and `mall_stats_hw_filter()` keep hardware state and stats synchronized.

Risks: singleton design means `mall_change()` returns `-EEXIST` once installed; deletion only marks `deleting` and relies on destroy path later; software behavior is bypassed entirely when `TCA_CLS_FLAGS_SKIP_SW` is set and offload does not succeed.

Study notes: read `mall_change()` and `mall_replace_hw_filter()` together to understand the software/offload contract. `mall_dump()` shows how packet counters and hw stats are merged for user space.
