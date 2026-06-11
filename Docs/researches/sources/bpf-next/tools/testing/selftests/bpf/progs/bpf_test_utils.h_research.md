# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_test_utils.h

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_test_utils.h`
Small utility header exposing `clobber_regs_stack()` to dirty registers/stack through `bpf_strtoul()` and `__sink()`. Used where tests need to stress register liveness or stack state.
