# Research: sources/bpf-next/samples/bpf/trace_output.bpf.c

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/trace_output.bpf.c`
- Purpose: minimal perf-event-output example that emits a tiny struct on each `ksyscall/write` hit.
- Key pieces: `my_map` is a `BPF_MAP_TYPE_PERF_EVENT_ARRAY`; `bpf_prog1()` fills `{ pid, cookie=0x12345678 }` and sends it with `bpf_perf_event_output()`.
- Integration/risk/study notes: paired with `trace_output_user.c`; hard-coded `max_entries = 2` assumes a small CPU count or that libbpf/userspace config is tolerant for the demo; no filtering means every traced write syscall generates output.
