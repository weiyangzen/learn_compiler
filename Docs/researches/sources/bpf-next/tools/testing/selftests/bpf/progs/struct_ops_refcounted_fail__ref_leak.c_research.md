# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_refcounted_fail__ref_leak.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_refcounted_fail__ref_leak.c`
Negative leak test: `refcounted_fail__ref_leak` exits without releasing the referenced `task` argument. The sole purpose is asserting unreleased-reference diagnostics.
