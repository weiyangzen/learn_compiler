# Research: sources/bpf-next/arch/arm64/include/asm/barrier.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/barrier.h`
Purpose: arch memory-barrier, event, speculation-control, and acquire/release load-store definitions. Key symbols: `sev/wfe/wfi`, `isb/dmb/dsb`, `spec_bar()`, `pmr_sync()`, `array_index_mask_nospec()`, `arch_counter_enforce_ordering()`, `__smp_store_release`, `__smp_load_acquire`, `smp_cond_load_*`. Depends on KASAN checks and alternative patching macros; integrates everywhere low-level ordering or speculation mitigation is needed. Risks/study: many paths are CPU-capability patched at runtime, and the typed acquire/release macros only handle 1/2/4/8-byte atomics.
