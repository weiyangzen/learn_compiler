# Research: sources/bcc/tests/cc/test_perf_event.cc

Source group: `group-000077-2e209b531abb`
Grouped report: `Docs/researches/groups/group-000077-2e209b531abb_research.md`

## `sources/bcc/tests/cc/test_perf_event.cc`
- Purpose: tests both reading from a `BPF_PERF_ARRAY` and attaching eBPF programs to perf events.
- Important symbols/config: inline BPF uses `BPF_PERF_ARRAY`, `perf_read`, `perf_counter_value`, `bpf_perf_prog_read_value`; host uses `open_perf_event`, `close_perf_event`, `attach_perf_event`, `detach_perf_event`.
- Dependencies: kernel guards `>=4.13`, `>=4.15`, perf event types from `<linux/perf_event.h>`, `getuid`, `sleep`.
- Integration role: validates perf-event plumbing in both directions: eBPF reading from configured perf counters and perf infrastructure invoking eBPF programs.
- Risks/study notes: counter values are timing-sensitive; comments already document conservative thresholds to reduce flakiness.
