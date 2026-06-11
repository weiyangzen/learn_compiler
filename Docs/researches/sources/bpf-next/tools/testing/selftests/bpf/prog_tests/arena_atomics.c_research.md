# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/arena_atomics.c

Source group: `group-004577-5767d2d0caf8`
Grouped report: `Docs/researches/groups/group-004577-5767d2d0caf8_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/arena_atomics.c`
Userspace harness for arena-specific atomic-operation BPF tests. Each helper runs a dedicated BPF program (`add`, `sub`, `and`, `or`, `xor`, `cmpxchg`, `xchg`, `uaf`, `load_acquire`, `store_release`) and validates arena/global state in the skeleton. It depends on `arena_atomics.skel.h` and test-run execution, with skip paths controlled by skeleton data (`skip_all_tests`, `skip_lacq_srel_tests`). Risk/study note: coverage is correctness-oriented for codegen/runtime semantics, not contention stress.
