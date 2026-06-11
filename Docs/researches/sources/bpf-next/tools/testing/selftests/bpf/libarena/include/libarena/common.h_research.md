# Research: sources/bpf-next/tools/testing/selftests/bpf/libarena/include/libarena/common.h

Source group: `group-004577-5767d2d0caf8`
Grouped report: `Docs/researches/groups/group-004577-5767d2d0caf8_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/libarena/include/libarena/common.h`
Defines common arena infrastructure for BPF and minimal userspace stand-ins. On BPF, it declares the global `arena` map (`BPF_MAP_TYPE_ARENA`, `BPF_F_MMAPABLE`, architecture-dependent `map_extra`), exports `zero` and `asan_violated`, declares malloc/free-style helpers, and adds `arena_subprog_init()` to force verifier arena association. Non-BPF mode provides integer typedefs and a dummy `arena_spinlock_t`. Main integration role is centralizing arena map definition and feature gating (`__BPF_FEATURE_ADDR_SPACE_CAST` is required).
