# Research: sources/bpf-next/include/trace/events/wbt.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/trace/events/wbt.h`
- Purpose: writeback-throttling tracepoints for blk-wbt statistics, latency thresholds, scaling steps, and timer state.
- Important symbols/config: device name is copied from `bdi_dev_name`; `wbt_stat` interprets `stat[0]` as read and `stat[1]` as write; latency/window values are normalized to microseconds via `div_u64(..., 1000)`.
- Dependencies/integration: tied to block writeback throttling internals in `blk-wbt.h` and backing-dev naming.
- Risks/study notes: the `rtime`/`wtime` fields are declared but never assigned or printed in the visible code, suggesting either vestigial layout or omitted usage.
