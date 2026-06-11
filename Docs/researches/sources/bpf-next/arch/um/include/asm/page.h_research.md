# Research: sources/bpf-next/arch/um/include/asm/page.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/asm/page.h`
- Purpose: core UML page-type and address-translation definitions.
- Important symbols: `pte_t`/`pgd_t`/`pmd_t`/`pud_t`, `pgprot_t`, `__pa/__va`, `PAGE_OFFSET`, `KERNELBASE`, `virt_addr_valid()`, and copy/clear page helpers.
- Dependencies/integration: depends on UML physical-memory translation helpers in `shared/mem.h` and on the selected page-table-level header.
- Risks/study notes: physical/virtual conversion is just offset arithmetic around `uml_physmem`, which is a central UML assumption.
