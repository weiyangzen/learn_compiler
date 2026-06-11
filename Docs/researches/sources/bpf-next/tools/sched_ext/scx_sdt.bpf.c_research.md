# Research: sources/bpf-next/tools/sched_ext/scx_sdt.bpf.c

Source group: `group-004569-eebda0898614`
Grouped report: `Docs/researches/groups/group-004569-eebda0898614_research.md`

## `sources/bpf-next/tools/sched_ext/scx_sdt.bpf.c`
- Purpose: sched_ext BPF scheduler that demonstrates arena-backed per-task storage plus a radix-tree-like allocator for task-local stats.
- Important symbols: `arena` map (`BPF_MAP_TYPE_ARENA`, arch-dependent `max_entries`/`map_extra`), `scx_alloc_*()` allocator path, `scx_task_map` task storage, `alloc_stats`, per-metric globals from `DEFINE_SDT_STAT`, `SCX_OPS_DEFINE(sdt_ops, ...)`.
- Dependencies: `scx/common.bpf.h`, `scx/bpf_arena_common.bpf.h`, local layout/types from `scx_sdt.h`, sched_ext helper APIs, UEI exit-reporting macros.
- Integration role: allocates `struct scx_stats` on `init_task`, updates stats in `select_cpu` / `enqueue` / `exit_task`, exposes counters through BSS for the userspace loader.
- Risks: verifier-sensitive loop patterns (`zero`, `can_loop`, `bpf_for`), hacky `scx_arena_subprog_init()` needed to make verifier associate arena pointers, global `alloc_lock` is a serialization hotspot, `arena_pages_used` exists in stats but is never updated in visible code.
- Study notes: the allocator is hierarchical bitmap allocation over `sdt_desc` + `sdt_chunk`; freeing bumps generation in `union sdt_id` and zeroes payload word-by-word to satisfy BPF constraints.
