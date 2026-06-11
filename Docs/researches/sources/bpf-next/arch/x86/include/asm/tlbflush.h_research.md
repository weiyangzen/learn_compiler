# Research: sources/bpf-next/arch/x86/include/asm/tlbflush.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/tlbflush.h`
- Main x86 TLB management header. Defines CR4 shadow helpers, per-CPU `tlb_state`, lazy-TLB entry, flush APIs, global-ASID helpers for broadcast TLB flush, `flush_tlb_info`, mm TLB generation logic, batching hooks, PTE/PMD flush-necessity checks, and LAM-related state updates.
- Integration spans context switch, PCID/ASID management, INVPCID/INVLPGB usage, MMU notifier interaction, lazy kernel-thread switching, and page-table update correctness. High-risk study areas: `tlb_state` invariants around `loaded_mm`, generation tracking vs actual flushes, broadcast/global ASID transitions, and the nuanced `pte_flags_need_flush()` logic that decides whether permission changes require invalidation.
