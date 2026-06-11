# Research: sources/bpf-next/tools/perf/util/bpf_trace_augment.c

Source group: `group-004547-8057b20b40e5`
Grouped report: `Docs/researches/groups/group-004547-8057b20b40e5_research.md`

## `sources/bpf-next/tools/perf/util/bpf_trace_augment.c`
- Purpose: userspace controller for augmented syscall tracing BPF programs.
- Important symbols/config: global `skel` and `bpf_output`; functions to prepare/load/attach, create/setup `bpf-output`, seed PID filter map, expose tail-call map FDs, and locate programs by section title.
- Dependencies/integration: pairs with `augmented_raw_syscalls.bpf.c`; integrates with perf `evlist` and `parse_event()`.
- Risks: global singleton state; `augmented_raw_syscalls_bpf__attach()` result is not checked; assumes output evsel is last and named `__augmented_syscalls__`.
- Study notes: the main job is plumbing program arrays and perf-event-array FDs so BPF can emit augmented payloads.
