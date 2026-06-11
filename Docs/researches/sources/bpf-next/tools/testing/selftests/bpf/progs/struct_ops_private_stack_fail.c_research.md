# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_private_stack_fail.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_private_stack_fail.c`
Negative/private-stack stress variant with swapped stack sizes relative to the previous file. It keeps the same control flow but changes frame pressure, so the integration role is exposing stack-sharing bugs or verifier limits in struct_ops trampolines.
