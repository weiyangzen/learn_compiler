# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_mtu.c

Source group: `group-004600-03f7ba09ea27`
Grouped report: `Docs/researches/groups/group-004600-03f7ba09ea27_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_mtu.c`
Single tc ingress test around `bpf_check_mtu()` and stack initialization. The key symbol is `tc_uninit_mtu()`, which intentionally passes an uninitialized `mtu` stack slot to a helper and expects only the unprivileged path to reject with an invalid stack read. Integration role is helper argument-initialization coverage for MTU checking in tc context.
