# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_sk_lookup_kern.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_sk_lookup_kern.c`
Older-style TC-side socket lookup selftest with one positive path and many negative resource-lifetime cases. Important functions are `get_tuple()`, `sk_lookup_success()`, and error programs like `err_use_after_free`, `err_modify_sk_pointer`, `err_no_release`, and `err_release_twice`. Its integration role is verifier enforcement for `bpf_sk_lookup_tcp()` reference lifetimes and pointer discipline.
