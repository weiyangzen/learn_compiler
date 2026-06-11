# Research: sources/bpf-next/arch/x86/include/asm/tlb.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/tlb.h`
- x86 TLB helper frontend. Defines `tlb_flush()` for `mmu_gather`, raw `invlpg`, and INVLPGB/TLBSYNC wrappers plus convenience flush helpers for PCID/global cases.
- Integration is MM unmap batching and hardware TLB invalidation. Risks: INVLPGB support is config/feature-gated, address/flag encoding is low-level, and some helpers require non-migration/preemption guards for correctness.
