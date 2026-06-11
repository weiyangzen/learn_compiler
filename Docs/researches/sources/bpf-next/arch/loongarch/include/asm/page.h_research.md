# Research: sources/bpf-next/arch/loongarch/include/asm/page.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/page.h`
- Purpose/keys: core page abstractions: hugepage geometry, `pte_t/pgd_t/pgprot_t`, physical/virtual conversions, `virt_to_page()`/`page_to_virt()`, and KFENCE-aware variants.
- Deps/role: sits at the center of memory management, depending on address-space constants, PFN helpers, and memory model headers.
- Risks/notes: `__pa/__va` are explicitly limited to mem-init contexts; dual DMW/TLB page translation paths under KFENCE show that kernel virtual address interpretation is nontrivial on LoongArch.
