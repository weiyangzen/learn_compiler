# Research: sources/bpf-next/block/blk-cgroup-rwstat.c

Source group: `group-000961-0f53238e2814`
Grouped report: `Docs/researches/groups/group-000961-0f53238e2814_research.md`

## `sources/bpf-next/block/blk-cgroup-rwstat.c`
- Purpose: implementation of legacy block-cgroup read/write/sync/async/discard statistics helpers guarded by `CONFIG_BLK_CGROUP_RWSTAT`.
- Important symbols/configuration: `blkg_rwstat_init/exit`, `__blkg_prfill_rwstat`, `blkg_prfill_rwstat`, and `blkg_rwstat_recursive_sum`. The code explicitly labels this API as legacy and not for new users.
- Key logic: per-CPU counters are initialized/destroyed in bulk; printing emits one line per counter plus a computed total; recursive sum walks online descendants under RCU while requiring the queue lock for online-state stability.
- Dependencies: the header `blk-cgroup-rwstat.h`, `percpu_counter`, `seq_file`, and blkcg descendant iteration macros from `blk-cgroup.h`.
- Integration role: provides reusable formatted stat output and hierarchical accumulation for BFQ and possibly other older blkcg policy code.
- Risks: comments note local-vs-recursive semantics differ because `aux_cnt` carries dead-child data only into recursive views. Callers must hold the queue lock for `blkg_rwstat_recursive_sum`; otherwise online filtering is not stable.
- Study notes: this file is straightforward; most policy decisions are in the header inline helpers and in whichever policy owns the actual stat fields.
