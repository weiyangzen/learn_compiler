# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_ksyms_weak.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_ksyms_weak.c`
Weak-ksym behavior test covering existing typed/typeless symbols, non-existing weak symbols, and `bpf_ksym_exists()`. Important outputs capture resolved addresses, while dead-code branches use weak functions only when existence predicates say they are present. Integration-wise it ensures weak resolution defaults to zero without verifier confusion.
