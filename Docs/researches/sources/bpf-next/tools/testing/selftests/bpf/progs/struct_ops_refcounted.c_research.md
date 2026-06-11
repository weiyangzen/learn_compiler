# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_refcounted.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_refcounted.c`
Positive verifier test for releasing a referenced task argument along both branches. `refcounted()` simply proves that a `__ref` context argument has usable ref semantics and that identical releases on multiple control-flow paths are accepted.
