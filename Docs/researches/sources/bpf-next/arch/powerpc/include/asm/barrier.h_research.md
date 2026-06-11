# Research: sources/bpf-next/arch/powerpc/include/asm/barrier.h

Source group: `group-000810-e75e84fb258d`
Grouped report: `Docs/researches/groups/group-000810-e75e84fb258d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/barrier.h`
Purpose: PowerPC memory barrier definitions for full, SMP, DMA, nospec, and persistent-memory ordering.

Important symbols/configuration: `__mb/__rmb/__wmb`, `__lwsync`, `__smp_*`, `data_barrier(x)`, `__smp_store_release`, `__smp_load_acquire`, `barrier_nospec()`, `pmem_wmb()`.

Dependencies: `ppc-opcode.h` for runtime-patchable barrier mnemonics; config selects `LWSYNC`, `mbar`, or `eieio` for `SMPWMB`.

Integration role: Fundamental ordering layer used by atomics, lock primitives, MM code, and speculation mitigations.

Risks: Commented semantics are subtle: `smp_mb()` still needs `sync`; `smp_wmb()` may map lighter. Runtime patching and Clang builtin conflicts are explicitly handled by `#undef __lwsync`.

Study notes: Distinguish “all memory” barriers from cacheable-memory-only SMP barriers.
