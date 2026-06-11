# Research: sources/bpf-next/tools/perf/util/bpf_skel/lock_contention.bpf.c

Source group: `group-004547-8057b20b40e5`
Grouped report: `Docs/researches/groups/group-004547-8057b20b40e5_research.md`

## `sources/bpf-next/tools/perf/util/bpf_skel/lock_contention.bpf.c`
- Purpose: BPF-side engine for lock contention accounting, filters, callstack capture, owner tracing, slab-aware lock naming, and delayed-lock injection.
- Important symbols/config: many maps (`stacks`, `tstamp`, `tstamp_cpu`, `lock_stat`, `task_data`, `lock_syms`, filters, owner maps, slab maps, `lock_delays`); control rodata for filters and aggregation mode; programs `contention_begin`, `contention_end`, `collect_lock_syms`, `end_timestamp`, `slab_cache_iter`.
- Dependencies/integration: paired with `bpf_lock_contention.c` and `lock_data.h`; uses CO-RE, weak kfuncs (`bpf_task_from_pid`, `bpf_get_kmem_cache`), raw BTF tracepoints, and BPF iterators.
- Risks: extremely verifier- and kernel-feature-sensitive; uses many conditional code paths for old/new kernel types; concurrency updates are partly nonatomic (`max/min` comments note this).
- Study notes: understand it in layers: filter admission, timestamp capture, aggregation-key selection, optional owner tracking, then userspace post-processing.
