# Research: sources/bpf-next/drivers/md/dm-vdo/time-utils.h

Source group: `group-002090-a809c4b5107b`
Grouped report: `Docs/researches/groups/group-002090-a809c4b5107b_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/time-utils.h`
- Purpose: simple time helpers for nanosecond/microsecond/second conversions.
- Key symbols/configuration: `ktime_to_seconds`, `current_time_ns(clockid_t)`, `current_time_us()`.
- Dependencies/integration: wraps `ktime_get_ns()` and `ktime_get_real_ns()` from kernel time APIs.
- Risks/study notes: `current_time_us()` uses realtime, not monotonic time; that matters if callers compare intervals across wall-clock changes.
