# Research: sources/bpf-next/samples/bpf/tracex6.bpf.c

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/tracex6.bpf.c`
- Purpose: demonstrates reading perf events from BPF via both `bpf_perf_event_read()` and `bpf_perf_event_read_value()` while triggered by kprobes.
- Key pieces: `counters` is a perf-event-array map populated by userspace; `bpf_prog1()` hooks `htab_map_get_next_key`, reads a CPU-local counter, and stores it in `values`; `bpf_prog2()` hooks `bpf_map_copy_value`, filters to hash maps by `map->map_type`, reads extended perf values, and stores them in `values2`.
- Integration/risk/study notes: driven by `tracex6_user.c`; the second hook exists because plain map lookups are often instrumentation-disabled for deadlock reasons; this sample is tightly bound to internal helper paths and kernel symbol names.
