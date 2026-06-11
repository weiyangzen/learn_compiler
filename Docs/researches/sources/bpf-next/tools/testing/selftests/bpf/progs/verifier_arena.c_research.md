# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_arena.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_arena.c`
Purpose: large arena-kfunc verifier/runtime suite covering allocation, free, reserve, iterator use, locking, and pointer-arithmetic typing for `__arena` pointers. Important symbols: mmapable `arena` map with `map_extra`, many `basic_alloc*`/`basic_reserve*`/`iter_maps*`/pointer-arithmetic tests, private BPF lock, and inline asm tests for arena pointer algebra. Dependencies/integration: uses `bpf_experimental.h`, `bpf_arena_common.h`, iterator contexts, and feature-guarded `__BPF_FEATURE_ADDR_SPACE_CAST`. Risks/study: split between sleepable `syscall` and non-sleepable `socket` coverage; key study points are address-space typing, reserve-vs-allocate semantics, and verifier trust of `struct bpf_map *`.
