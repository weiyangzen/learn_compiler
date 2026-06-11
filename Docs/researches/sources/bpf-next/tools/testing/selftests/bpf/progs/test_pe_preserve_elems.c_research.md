# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_pe_preserve_elems.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_pe_preserve_elems.c`
Perf-event-array preservation flag test. Two `PERF_EVENT_ARRAY` maps differ only by `BPF_F_PRESERVE_ELEMS`, and two raw tracepoint programs call `bpf_perf_event_read_value()` on them. Its role is to validate map-creation/linker behavior around element preservation, not event semantics.
