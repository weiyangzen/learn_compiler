# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_get_stack_rawtp.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_get_stack_rawtp.c`
Raw tracepoint stack-capture test covering kernel stack, user stack, build-ID stack, and combined stack writes into a single raw buffer. Important symbols are `stackdata_map`, oversized `rawdata_map`, `bpf_get_stack()`, and `bpf_perf_event_output()`. The integration role is verifier/helper behavior validation; the big study note is the detailed comment explaining why the raw buffer is doubled to satisfy range analysis.
