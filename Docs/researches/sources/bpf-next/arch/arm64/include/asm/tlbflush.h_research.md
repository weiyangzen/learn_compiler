# Research: sources/bpf-next/arch/arm64/include/asm/tlbflush.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/tlbflush.h`
Purpose: full arm64 TLB invalidation implementation. It defines raw `__tlbi`/user-TLBI helpers, TTL and range-operand encoding, erratum `4193714` DVMSync support, flush APIs for whole-MM/range/page/kernel, batch-flush support, notifier interactions, and PTE-change flush tests. Risks: barrier sequencing is critical, `TLBF_*` flags deliberately allow unsafe optimizations if misapplied, LPA2 plus TLB-range alignment rules are subtle, and `__pte_flags_need_flush()` only considers hardware-visible bits.
