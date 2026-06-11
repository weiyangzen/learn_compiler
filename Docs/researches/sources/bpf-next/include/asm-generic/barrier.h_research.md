# Research: sources/bpf-next/include/asm-generic/barrier.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/asm-generic/barrier.h`
- Purpose: generic memory-barrier framework defining default full/read/write, DMA, SMP, acquire/release, conditional-load, persistent-memory, and virtualization ordering primitives.
- Important symbols: `mb/rmb/wmb`, `smp_*`, `virt_*`, `__smp_store_release`, `__smp_load_acquire`, `smp_cond_load_relaxed/acquire`, and `pmem_wmb`.
- Dependencies/integration: uses compiler barriers, KCSAN instrumentation hooks, and architecture-provided `__mb`/`__smp_mb` style overrides when available. It is foundational for almost all low-level concurrency code.
- Risks/study notes: semantics differ between SMP and !SMP builds, with many operations degenerating to compiler barriers on UP. The header carefully layers instrumentation around architecture hooks, so direct architecture overrides must preserve those ordering contracts.
