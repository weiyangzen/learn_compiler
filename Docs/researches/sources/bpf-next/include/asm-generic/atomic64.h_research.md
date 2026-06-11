# Research: sources/bpf-next/include/asm-generic/atomic64.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/asm-generic/atomic64.h`
- Purpose: generic 64-bit atomic API surface for architectures without native 64-bit atomics.
- Important symbols: `atomic64_t`, `ATOMIC64_INIT`, extern `generic_atomic64_*` functions, and aliases to `arch_atomic64_*`.
- Dependencies/integration: only declarations are here; implementations live elsewhere, typically spinlock-based. This header standardizes the arch-facing API.
- Risks/study notes: because implementations are out-of-line, performance is likely much worse than native atomics. The aligned `counter` field shows ABI/layout sensitivity for 64-bit access even on 32-bit systems.
