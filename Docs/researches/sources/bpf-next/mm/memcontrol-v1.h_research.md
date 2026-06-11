# Research: sources/bpf-next/mm/memcontrol-v1.h

Source group: `group-004005-2100a33726e2`
Grouped report: `Docs/researches/groups/group-004005-2100a33726e2_research.md`

## `sources/bpf-next/mm/memcontrol-v1.h`

Purpose: shared declarations for memcg iteration helpers plus the public v1-only interface surface used by the rest of MM/memcg code. It cleanly compiles away most v1 behavior when `CONFIG_MEMCG_V1` is disabled.

Important symbols/configuration: iteration macros `for_each_mem_cgroup_tree` and `for_each_mem_cgroup`; `do_memsw_account()` as the key feature test for legacy unified memory+swap accounting; v1 hooks such as `memcg1_memcg_init()`, `memcg1_remove_from_trees()`, `memcg1_oom_prepare()/finish()/recover()`, `memcg1_commit_charge()`, `memcg1_uncharge_batch()`, `memcg1_stat_format()`, `memcg1_account_kmem()`, `memcg1_charge_skmem()`, and exported file tables `memsw_files[]` / `mem_cgroup_legacy_files[]`. `enum res_type` encodes legacy cgroup file classes into `cftype->private`.

Dependencies: requires `struct mem_cgroup`, `struct folio`, `struct seq_buf`, `gfp_t`, `struct cftype`, page counters, and cgroup subsystem state from headers not shown here. Many declarations are consumed by `memcontrol-v1.c` and other memcg core files.

Integration role: this is the compile-time seam between generic memcg code and cgroup-v1-specific behavior. With `CONFIG_MEMCG_V1=y`, callers get real hooks and file tables; otherwise they get inline no-op or permissive stubs so the rest of the subsystem can call these APIs unconditionally.

Risks: behavior changes materially with `CONFIG_MEMCG_V1`; callers must understand that many hooks become no-ops and `do_memsw_account()` becomes false. The header intentionally mixes v1-only and common declarations, so misuse in new code could accidentally perpetuate legacy interfaces.

Study notes: this header is best read as the contract for the `.c` file. The most informative items are the stubs in the `#else` branch, because they show which legacy behaviors the wider subsystem is allowed to assume unconditionally and which collapse away entirely when v1 support is absent.
