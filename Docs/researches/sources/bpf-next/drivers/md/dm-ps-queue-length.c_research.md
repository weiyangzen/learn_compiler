# Research: sources/bpf-next/drivers/md/dm-ps-queue-length.c

Source group: `group-002081-1d590928dffd`
Grouped report: `Docs/researches/groups/group-002081-1d590928dffd_research.md`

## `sources/bpf-next/drivers/md/dm-ps-queue-length.c`
- Purpose: classic DM multipath selector that chooses the valid path with the fewest in-flight I/Os.
- Important symbols: `struct path_info.qlen` tracks in-flight count; `ql_select_path()` scans valid paths for minimum `qlen` and rotates the winner to the tail to break ties fairly; `ql_start_io()`/`ql_end_io()` increment/decrement the queue length.
- Dependencies: DM path-selector API, list management, spinlocks, atomics.
- Integration role: simple load-based selector for environments where request count is a sufficient proxy for path congestion.
- Risks: `repeat_count` is parsed for compatibility but forced to `1` if larger and is not used in runtime selection. Path choice is count-based only, ignoring I/O size and latency heterogeneity.
- Study notes: this is the minimal “least outstanding requests” policy; compare with `service-time`, which adds throughput weighting, and `historical-service-time`, which adds latency history.
