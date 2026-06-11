# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_nulled_out_cb.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_nulled_out_cb.c`
Minimal struct_ops callback (`test_1_turn_off`) with an obvious out-of-bounds risk (`arr[rand]`). This is likely used to test loader behavior when callbacks are nulled/disabled elsewhere; visible risk is intentional unsafe indexing.
