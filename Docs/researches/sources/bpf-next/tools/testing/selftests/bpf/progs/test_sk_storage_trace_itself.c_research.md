# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_sk_storage_trace_itself.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_sk_storage_trace_itself.c`
Tracing selftest that attaches to `bpf_sk_storage_free` itself and attempts `bpf_sk_storage_get()` with `BPF_SK_STORAGE_GET_F_CREATE` on the socket being freed. Important symbols are `sk_stg_map` and `trace_bpf_sk_storage_free()`. It exists to validate that tracing this lifecycle path is safe and that storage lookup/create semantics behave as expected.
