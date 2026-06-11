# Research: sources/bpf-next/arch/arm64/include/asm/pgalloc.h

Source group: `group-000728-3f88e9b1bc09`
Grouped report: `Docs/researches/groups/group-000728-3f88e9b1bc09_research.md`

## `sources/bpf-next/arch/arm64/include/asm/pgalloc.h`
- Purpose: arm64 page-table allocation/population helpers for each level.
- Key symbols/config: `__{pud,p4d,pgd,pmd}_populate()` and public `pud_populate()`, `p4d_populate()`, `pgd_populate()`, `pmd_populate*_kernel()` select AF/PXN/UXN bits depending on whether the target is `init_mm` or a userspace MM.
- Integration/risk/study: depends on `pgtable-hwdef.h`, processor/cache/TLB headers, and generic pgalloc; key detail is how kernel vs user tables differ in execute-never bits at intermediate levels.
