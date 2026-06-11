# Research: sources/bpf-next/arch/arc/include/asm/tlbflush.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/tlbflush.h`
Declares local TLB flush helpers and maps global `flush_tlb_*` macros directly to local versions on UP, or to extern functions on SMP. It also exposes PMD-range flush when THP is enabled. Integration role is arch MM invalidation API. Risk: behavior splits sharply by SMP config.
