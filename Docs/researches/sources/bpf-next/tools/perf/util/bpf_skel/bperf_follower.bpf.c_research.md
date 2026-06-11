# Research: sources/bpf-next/tools/perf/util/bpf_skel/bperf_follower.bpf.c

Source group: `group-004547-8057b20b40e5`
Grouped report: `Docs/researches/groups/group-004547-8057b20b40e5_research.md`

## `sources/bpf-next/tools/perf/util/bpf_skel/bperf_follower.bpf.c`
- Purpose: per-session follower BPF program that subscribes to shared leader deltas and accumulates counts for a selected filter scope.
- Important symbols/config: maps `diff_readings`, `accum_readings`, `filter`; globals `type`, `enabled`, `inherit`; programs `fexit_XXX`, `on_newtask`, `on_exittask`.
- Dependencies/integration: attached as `fexit` to the leader `on_switch` program by `bpf_counter.c`; filter map is populated from CPU or thread maps in userspace.
- Risks: filter deletion on task exit is lazy (`exited` flag); TGID handling is subtle and depends on `inherit`; assumes leader diff map reuse is correctly wired before load.
- Study notes: `BPERF_FILTER_TGID` uses PID keys when inheritance is disabled to avoid counting fresh children.
