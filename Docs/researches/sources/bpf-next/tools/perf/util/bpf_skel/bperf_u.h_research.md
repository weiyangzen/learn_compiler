# Research: sources/bpf-next/tools/perf/util/bpf_skel/bperf_u.h

Source group: `group-004547-8057b20b40e5`
Grouped report: `Docs/researches/groups/group-004547-8057b20b40e5_research.md`

## `sources/bpf-next/tools/perf/util/bpf_skel/bperf_u.h`
- Purpose: shared user/BPF definitions for bperf follower filtering.
- Important symbols/config: `enum bperf_filter_type`, `struct bperf_filter_value { accum_key, exited; }`.
- Dependencies/integration: consumed by `bperf_follower.bpf.c` and `bpf_counter.c`.
- Risks: layout must remain identical on both sides.
- Study notes: `accum_key` maps a runtime entity to a slot in `accum_readings`.
