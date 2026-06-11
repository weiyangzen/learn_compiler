# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_kernel_flag.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_kernel_flag.c`
Sleepable LSM test for the `kernel` boolean argument on the `bpf` LSM hook. The program rejects operations only when `kernel` is true and the current TID matches `monitored_tid`. Integration-wise it validates hook ABI and flag propagation rather than access policy complexity.
