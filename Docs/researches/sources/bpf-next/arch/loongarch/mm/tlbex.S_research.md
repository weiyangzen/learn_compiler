# Research: sources/bpf-next/arch/loongarch/mm/tlbex.S

Source group: `group-000751-960c5461c459`
Grouped report: `Docs/researches/groups/group-000751-960c5461c459_research.md`

## `sources/bpf-next/arch/loongarch/mm/tlbex.S`
- Purpose: LoongArch TLB exception handlers and software refill paths in assembly.
- Important symbols: `handle_tlb_load/store/modify`, PTW variants, `handle_tlb_refill`, and generated `tlb_do_page_fault_{0,1}` stubs.
- Dependencies/integration: walks page tables manually from CSR `PGD{L,H}` when PTW is absent, updates PTE valid/dirty bits atomically on SMP, handles huge-page PMD entries, and falls back into `do_page_fault`.
- Risks: this is ABI-critical trap code with dense bit manipulation; huge-page path rewrites `_PAGE_HGLOBAL` into hardware global bit layout; SMP LL/SC sequences must be exact to avoid lost PTE updates.
- Study notes: compare with `pgtable.c` and `hugetlbpage.c` to understand how software page-table encoding is translated into `TLBELO0/1`.
