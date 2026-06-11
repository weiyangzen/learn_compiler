# Research: sources/bpf-next/include/linux/taskstats_kern.h

Source group: `group-003818-a500db819072`
Grouped report: `Docs/researches/groups/group-003818-a500db819072_research.md`

## `sources/bpf-next/include/linux/taskstats_kern.h`
- Purpose: kernel-side taskstats support declarations.
- Important symbols: global cache/mutex `taskstats_cache`, `taskstats_exit_mutex`; helper `taskstats_tgid_free()`; hooks `taskstats_exit()` and `taskstats_init_early()`.
- Configuration/dependencies: active only under `CONFIG_TASKSTATS`; depends on taskstats UAPI, `signal_struct`, and slab cache APIs.
- Integration role: provides exit-time accounting/reporting hooks and cache lifetime management for per-thread-group stats.
- Risks/study notes: `taskstats_tgid_free()` only frees `sig->stats` if non-null and assumes allocation source matches `taskstats_cache`; stubs under `CONFIG_TASKSTATS=n` mean callers do not need ifdefs.
