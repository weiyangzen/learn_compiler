# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_ksyms_btf_null_check.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_ksyms_btf_null_check.c`
Negative verifier test showing that null-checking one percpu pointer does not validate another unrelated one. The program checks `active` but then dereferences `rq` without proving it non-null. It exists to pin verifier pointer-identity tracking for `bpf_per_cpu_ptr()` results.
