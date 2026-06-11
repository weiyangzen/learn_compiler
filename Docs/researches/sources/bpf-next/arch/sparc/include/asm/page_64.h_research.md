# Research: sources/bpf-next/arch/sparc/include/asm/page_64.h

Source group: `group-000885-f27035c29bb5`
Grouped report: `Docs/researches/groups/group-000885-f27035c29bb5_research.md`

## `sources/bpf-next/arch/sparc/include/asm/page_64.h`
- Purpose: sparc64 page helpers, huge-page geometry, typed page-table wrappers, and VA-hole policy.
- Key symbols/config: huge page shifts/sizes, `DCACHE_ALIASING_POSSIBLE`, `clear_page`/user-page copy hooks, `STRICT_MM_TYPECHECKS`, `sparc64_va_hole_*`, `VA_EXCLUDE_*`, `TASK_UNMAPPED_BASE`, `MAX_PHYS_ADDRESS_BITS`, `PAGE_OFFSET`, `__pa/__va`, and `virt_addr_valid`.
- Dependencies/integration: central to sparc64 MM layout, THP/hugetlb setup, and user address-space placement.
- Risks/study notes: unlike sparc32, `PAGE_OFFSET` is a runtime variable, and user mappings avoid a VA hole plus 4GB guard zones on each side.
