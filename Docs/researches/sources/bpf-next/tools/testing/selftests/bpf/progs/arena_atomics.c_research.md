# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/arena_atomics.c

Source group: `group-004590-e88cb5a2d521`
Grouped report: `Docs/researches/groups/group-004590-e88cb5a2d521_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/arena_atomics.c`
- Purpose: large BPF-side coverage program for arena-backed globals and arena page memory under atomic operations, including memory-ordering instructions and UAF recovery behavior.
- Important symbols/config: defines an mmapable `BPF_MAP_TYPE_ARENA` with architecture-specific `map_extra`; `skip_all_tests` / `skip_lacq_srel_tests` are compile/arch feature gates; multiple programs (`add`, `sub`, `and`, `or`, `xor`, `cmpxchg`, `xchg`, `uaf`, `load_acquire`, `store_release`) operate on `__arena_global` variables or allocated pages.
- Dependencies/integration: depends on compiler feature macros, `bpf_arena_common.h`, inline raw BPF instruction emission via `BPF_ATOMIC_OP`, and tracing/syscall/raw tracepoint attach types.
- Risks/study notes: this file is very ABI- and architecture-sensitive. The `uaf` program intentionally performs atomics on freed arena pages for non-arm64/non-x86 targets to verify kernel recovery, while `load_acquire`/`store_release` only compile into real tests on supported arches/toolchains.
