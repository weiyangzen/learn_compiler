# Research: sources/bpf-next/arch/alpha/include/asm/tlbflush.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/tlbflush.h`
Purpose: Alpha TLB flush operations for current/other MM contexts. Key symbols: `ev5_flush_tlb_current()`, `ev5_flush_tlb_current_page()`, `flush_tlb*` inline wrappers, SMP extern declarations. Depends on `__load_new_mm_context()`, PAL `tbi/tbia`, and `mm->context`. Role: invalidation strategy is mostly “new ASN for current mm, zero context for others.” Risks/study: executable-page flushes force full context reload because Alpha cannot invalidate a single I-cache page.
