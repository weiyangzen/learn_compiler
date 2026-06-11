# Research: sources/bpf-next/arch/openrisc/include/asm/tlbflush.h

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/openrisc/include/asm/tlbflush.h`
- Purpose: TLB flush API declarations and UP/SMP dispatch layer.
- Important symbols: `local_flush_tlb_*`, `flush_tlb*`, `flush_tlb_kernel_range()`.
- Dependencies/integration: implementations in `mm/tlb.c` and SMP wrappers in `kernel/smp.c`; `flush_tlb()` uses `current->mm`.
- Risks/study notes: `flush_tlb_kernel_range()` passes `NULL` VMA and relies on implementation tolerating that.
