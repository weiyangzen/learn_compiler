# Research: sources/bpf-next/tools/testing/selftests/bpf/libarena/include/bpf_may_goto.h

Source group: `group-004577-5767d2d0caf8`
Grouped report: `Docs/researches/groups/group-004577-5767d2d0caf8_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/libarena/include/bpf_may_goto.h`
Defines `can_loop` and `cond_break[_label]` using BPF `may_goto` support or raw instruction encoding fallback. Its purpose is to make open-coded loops acceptable to the verifier while preserving bounded escape paths. Integration role is broad: arena allocator, ASAN, and spinlock code use these macros to justify potentially unrolled/polled loops. Risk is ISA/compiler coupling: the fallback emits endian-sensitive raw bytes, so correctness depends on BPF backend expectations.
