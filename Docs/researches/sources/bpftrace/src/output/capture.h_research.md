# Research: sources/bpftrace/src/output/capture.h

Source group: `group-004693-7f4c58ec77f1`
Grouped report: `Docs/researches/groups/group-004693-7f4c58ec77f1_research.md`

## `sources/bpftrace/src/output/capture.h`
- Purpose: output decorator that forwards all events while counting errors, lost events, and attached probes.
- Important symbols: `CaptureOutput`, counters `error_count`, `lost_events_count`, `attached_probes_count`.
- Dependencies: `output/output.h`.
- Integration role: useful for tests/bench harnesses or higher-level orchestration that needs side-channel statistics without changing emitted output.
- Risks: not thread-safe; counters increment on forwarded calls only, so bypassing this wrapper elsewhere would miss events.
- Study notes: `printf()` treats `PrintfSeverity::ERROR` specially, and `runtime_error()` also increments `error_count`.
