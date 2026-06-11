# Research: sources/bpf-next/arch/arm64/include/asm/pgtable-prot.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/pgtable-prot.h`
Purpose: arm64 page-protection and software PTE-bit definitions. Key symbols include software bits like `PTE_WRITE`/`PTE_DIRTY`/`PTE_SPECIAL`, default protection templates (`PROT_*`, `PAGE_*`), LPA2-sensitive `PTE_MAYBE_SHARED`/`PHYS_MASK_SHIFT`, realm-sharing via `PROT_NS_SHARED`, and PIE permission tables `PIE_E0`/`PIE_E1` built from `pte_pi_index()`. Integration: consumed by generic page-table code and `pgtable.h`; risks are the overloaded encodings (`PTE_WRITE == PTE_DBM`, present-invalid vs valid), runtime feature dependence (`arm64_use_ng_mappings`, `lpa2_is_enabled()`, BTI), and the need to keep PIE comments/table entries aligned with real bit encodings.
