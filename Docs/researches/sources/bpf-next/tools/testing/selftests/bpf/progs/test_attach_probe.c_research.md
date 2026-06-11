# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_attach_probe.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_attach_probe.c`
Comprehensive attach-format test for ksyscall/kretprobe/uprobe/uretprobe, including auto-attach section syntax and sleepable uprobe behavior. Important pieces are `BPF_KSYSCALL`, `BPF_KRETPROBE`, `BPF_UPROBE`, `BPF_URETPROBE`, weak `bpf_copy_from_user_str`, and helper verifiers `verify_sleepable_user_copy*()`; this file is a dense attachment/ABI surface reference.
