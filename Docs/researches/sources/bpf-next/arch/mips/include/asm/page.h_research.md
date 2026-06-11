# Research: sources/bpf-next/arch/mips/include/asm/page.h

Source group: `group-000781-c547399cc990`
Grouped report: `Docs/researches/groups/group-000781-c547399cc990_research.md`

## `sources/bpf-next/arch/mips/include/asm/page.h`
Purpose: MIPS page/MMU primitives: physical/virtual translation, page type wrappers, huge-page sizing, alias handling, and page-copy helpers. Important symbols: `page_size_ftlb()`, `HPAGE_*`, `ARCH_PFN_OFFSET`, `clear_user_page`, `pte_t/pgd_t/pgprot_t`, `__pa`, `__va`, `virt_to_pfn`, `virt_addr_valid`, and `kaslr_offset()`.

Dependencies/integration: pulls in MIPS register/space headers, VDSO page definitions, generic memory model helpers, and uses architecture hooks like `flush_data_cache_page`. Risks/study notes: address translation changes with 32/64-bit mode and EVA, huge-page macros are compile-time gated, and alias detection affects cache maintenance correctness.
