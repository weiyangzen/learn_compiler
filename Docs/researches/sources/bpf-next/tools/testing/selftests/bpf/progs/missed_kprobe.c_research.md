# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/missed_kprobe.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/missed_kprobe.c`
Purpose: recursion/missed-event test where a kprobe handler triggers another kprobed function via `bpf_kfunc_common_test()`. The `fentry` trigger just causes the target function to run. Risk focus is whether nested probe-triggered execution is suppressed correctly.
