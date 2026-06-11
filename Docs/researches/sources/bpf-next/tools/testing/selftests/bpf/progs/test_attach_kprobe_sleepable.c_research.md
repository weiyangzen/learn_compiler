# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_attach_kprobe_sleepable.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_attach_kprobe_sleepable.c`
A simple kprobe program intended to be marked sleepable from user space and then rejected for attachment. The file’s purpose is attach-time validation, not runtime logic; `kprobe_res` is the only observable state.
