# Research: sources/bpf-next/arch/powerpc/include/asm/page.h

Source group: `group-000814-46ed0777147e`
Grouped report: `Docs/researches/groups/group-000814-46ed0777147e_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/page.h`
- Purpose: core PowerPC page/address translation header spanning PPC32 and PPC64.
- Important symbols/config: `HPAGE_*`, `KERNELBASE/PAGE_OFFSET/PHYSICAL_START/MEMORY_START`, `__va/__pa` variants, `virt_to_pfn`, `virt_addr_valid`, `is_kernel_addr`, and inclusion of page-table type headers.
- Dependencies/integration: everything memory-management-related depends on these translations and layout constants; behavior diverges sharply across BookE relocatable kernels, classic PPC32, and PPC64.
- Risks/study notes: the detailed relocation comments matter; PPC32 BookE relocatable kernels use `virt_phys_offset`, not the simpler `PAGE_OFFSET` arithmetic.
