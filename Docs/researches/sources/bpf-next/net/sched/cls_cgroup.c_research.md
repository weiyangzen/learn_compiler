# Research: sources/bpf-next/net/sched/cls_cgroup.c

Source group: `group-004130-8647ce0660a7`
Grouped report: `Docs/researches/groups/group-004130-8647ce0660a7_research.md`

## `sources/bpf-next/net/sched/cls_cgroup.c`
- Purpose: classifier that maps packets to the sending task’s cgroup classid, optionally gated by ematches and post-processed by tc actions.
- Important symbols: `cls_cgroup_head` is effectively the single installed rule; `cls_cgroup_classify()` fetches `task_get_classid(skb)` and executes `tcf_exts`; `cls_cgroup_change()` replaces the whole head via RCU; delete is intentionally unsupported with `-EOPNOTSUPP`.
- Configuration/details: only `TCA_CGROUP_EMATCHES` is parsed locally; there is no handle lookup implementation beyond the single root object, and `cls_cgroup_init()` does not preallocate state.
- Dependencies: depends on cgroup classid plumbing (`task_get_classid`), ematch tree support, tc action validation/execution, and deferred destruction through `tcf_queue_work()`.
- Integration role: registers classifier kind `"cgroup"` and plugs into generic cls API as a singleton classifier instance rather than a multi-filter list or IDR-backed table.
- Risks: only one head exists per `tcf_proto`, so change semantics are replace-whole-object; `cls_cgroup_dump()` assumes a non-NULL head, while init permits `tp->root == NULL`, so callers must respect normal control-flow guarantees; delete being unsupported means userspace must replace or remove at the parent proto level.
- Study notes: useful contrast with `cls_basic`: same action/ematch utilities, but much smaller private data model and no per-filter handle management.
