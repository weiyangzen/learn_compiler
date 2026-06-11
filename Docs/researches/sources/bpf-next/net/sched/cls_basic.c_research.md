# Research: sources/bpf-next/net/sched/cls_basic.c

Source group: `group-004130-8647ce0660a7`
Grouped report: `Docs/researches/groups/group-004130-8647ce0660a7_research.md`

## `sources/bpf-next/net/sched/cls_basic.c`
- Purpose: simple ordered-list classifier that matches optional ematches and executes attached tc actions/police entries, returning a configured `tcf_result`.
- Important symbols: `basic_head` owns filter list plus `handle_idr`; `basic_filter` stores handle, `tcf_exts`, ematch tree, result, percpu counters, and deferred-free work; runtime path is `basic_classify()`, configuration path is `basic_change()`, teardown is `basic_delete()/basic_destroy()`.
- Configuration/details: no classifier-specific Kconfig branches in this file, but action support depends on generic `tcf_exts_*`; counters are percpu via `struct tc_basic_pcnt`.
- Dependencies: relies on `cls_api.c` calling its `tcf_proto_ops`; uses ematch engine (`tcf_em_tree_*`), action validation/execution (`tcf_exts_validate()`, `tcf_exts_exec()`), filter binding helpers, IDR handle allocation, and deferred destruction through `tcf_queue_work()`.
- Integration role: registers as classifier kind `"basic"` through `cls_basic_ops`; netlink CRUD from `cls_api.c` resolves into these callbacks.
- Risks: linear scan over `head->flist` means match cost scales with number of filters; replacement/delete paths depend on RCU plus queued destruction, so stale references are expected until grace/work completion; `basic_get()` walks non-RCU under RTNL assumptions.
- Study notes: this is the cleanest reference implementation for a classic tc classifier: init private root, parse options, allocate handle, validate ematches/actions, list insert/replace, dump stats/options.
