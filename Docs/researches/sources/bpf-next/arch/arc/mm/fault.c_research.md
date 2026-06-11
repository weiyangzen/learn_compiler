# Research: sources/bpf-next/arch/arc/mm/fault.c

Source group: `group-000683-c8ad286fa701`
Grouped report: `Docs/researches/groups/group-000683-c8ad286fa701_research.md`

## `sources/bpf-next/arch/arc/mm/fault.c`
Purpose: ARC page-fault handler for user faults plus special handling for kernel vmalloc/fixmap-style addresses. Important symbols are `handle_kernel_vaddr_fault` and `do_page_fault`; the latter decodes write/exec from `regs->ecr`, finds/locks the VMA, calls `handle_mm_fault`, handles retry/completion/error cases, and falls back to `fixup_exception` or `die`. Dependencies are core MM fault helpers, VMA permission flags, ARC exception-cause encoding, and exception-table support. Integration role: main synchronous fault path bridging ARC exception state to generic Linux VM resolution. Risk/study note: `handle_kernel_vaddr_fault` only mirrors upper page-table levels and explicitly does not create the TLB entry; understanding who fills the TLB afterward is important when studying fast vs slow refill behavior.
