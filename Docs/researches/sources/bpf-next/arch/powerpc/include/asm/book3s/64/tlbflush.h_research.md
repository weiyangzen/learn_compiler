# Research: sources/bpf-next/arch/powerpc/include/asm/book3s/64/tlbflush.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/book3s/64/tlbflush.h`
Purpose: 64-bit Book3S TLB flush front-end that dispatches to radix or hash MMU backends. It centralizes generic names like `flush_tlb_range()`, `tlb_flush()`, and boot/machine-check-safe full invalidation helpers.
Key symbols/config: `TLB_INVAL_SCOPE_*`, `tlbiel_all()`, `tlbiel_all_lpid()`, `flush_*_tlb_range()`, `pte_needs_flush()`, `huge_pmd_needs_flush()`, `tlbie_enabled`. Dependencies are `linux/mm_types.h`, `linux/mmu_notifier.h`, and backend headers `tlbflush-hash.h` / `tlbflush-radix.h`.
Integration/risk/study: Most functions are radix-only and no-op on hash except full gather flushes, so callers rely on backend semantics. `__pte_flags_need_flush()` encodes a subtle permission/bit-transition policy with `VM_WARN_ON_ONCE()` assumptions about present user PTEs; this is the main correctness hotspot.
