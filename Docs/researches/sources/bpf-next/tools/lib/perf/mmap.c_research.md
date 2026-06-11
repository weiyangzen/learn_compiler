# Research: sources/bpf-next/tools/lib/perf/mmap.c

Source group: `group-004429-a2d10ebf960b`
Grouped report: `Docs/researches/groups/group-004429-a2d10ebf960b_research.md`

## `sources/bpf-next/tools/lib/perf/mmap.c`
Main perf ring-buffer implementation: mapping/unmapping, refcounting, overwrite vs non-overwrite consumption, event extraction across wraparound, and fast self-read of PMU counters from the metadata page. Important symbols are `perf_mmap__read_init/read_event/read_done/consume`, architecture-specific `read_perf_counter()`/`read_timestamp()` helpers, and `perf_mmap__read_self()`; major risks are concurrency with kernel-updated heads, wraparound copy correctness, overwrite-buffer truncation handling, and architecture-specific PMU counter quirks.
