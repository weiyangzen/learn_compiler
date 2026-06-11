# Research: sources/bpf-next/tools/perf/util/util.c

Source group: `group-004563-d0a530b76582`
Grouped report: `Docs/researches/groups/group-004563-d0a530b76582_research.md`

## `sources/bpf-next/tools/perf/util/util.c`
Large miscellaneous utility file: global mode flags (`perf_host/guest`, singlethreaded), sysctl reads, directory creation/removal, cpumask formatting, perf-data cleanup, directory listing, paranoid checks, debuginfod environment setup, chroot-aware filename rewriting, dynamic array growth, and fallback wrappers like `sched_getcpu`/`scandirat`. Important symbols include `event_attr_init`, `rm_rf_depth_pat`, `cpumask_to_cpulist`, `perf_event_paranoid_check`, `perf_debuginfod_setup`, `filename_with_chroot`, and `do_realloc_array_as_needed`. Dependencies span proc/sysfs wrappers, capability checks, bitmap helpers, and string-list utilities; this file is general infrastructure used all over perf. Risks are heterogeneous: some helpers mutate input buffers, some encode policy, and `do_realloc_array_as_needed` allocates a new buffer without freeing the old one, so callers rely on ownership conventions outside this function.
