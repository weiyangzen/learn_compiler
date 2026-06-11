# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/atomics.c

Source group: `group-004577-5767d2d0caf8`
Grouped report: `Docs/researches/groups/group-004577-5767d2d0caf8_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/atomics.c`
Userspace harness for generic BPF atomic instruction tests, parallel to `arena_atomics.c` but using standard map/data/BSS storage. Each subtest runs a dedicated program and asserts expected updated values/results for add/sub/bitwise/cmpxchg/xchg operations. Dependencies are `atomics.lskel.h`, session keyring setup, and a skeleton `skip_tests` gate for missing Clang support. Study note: comparing this with `arena_atomics.c` is useful for separating generic atomic semantics from arena-address-space-specific behavior.
