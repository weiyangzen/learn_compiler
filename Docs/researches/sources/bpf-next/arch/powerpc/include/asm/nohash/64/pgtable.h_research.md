# Research: sources/bpf-next/arch/powerpc/include/asm/nohash/64/pgtable.h

Source group: `group-000814-46ed0777147e`
Grouped report: `Docs/researches/groups/group-000814-46ed0777147e_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/nohash/64/pgtable.h`
- Purpose: main 64-bit non-hash page-table definition for Book3E-style kernels.
- Important symbols/config: kernel virtual layout (`KERN_VIRT_*`, `VMALLOC_*`, `KERN_IO_*`, `VMEMMAP_*`), inclusion of `pte-e500.h`, PMD/PUD helpers, swap-entry encoding, hugepage write-protect helper, and vmemmap mapping APIs.
- Dependencies/integration: central to address-space layout, page-table walking, hugepage operations, and exception patching in 64-bit non-hash kernels.
- Risks/study notes: layout constants are ABI-critical for kernel mappings; `pmd_bad/pud_bad` rely on `is_kernel_addr()`, so pointer-tagging assumptions are baked in.
