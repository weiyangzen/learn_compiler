# Research: sources/bpf-next/arch/openrisc/include/asm/page.h

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/openrisc/include/asm/page.h`
Purpose: core OpenRISC page/address definitions. Important symbols are `PAGE_OFFSET/KERNELBASE`, typed `pte_t/pgd_t/pgprot_t`, `__va/__pa`, `virt_to_pfn`, `virt_to_page`, and `virt_addr_valid`; it includes `asm/setup.h` because FDT code needs it. Integration role: foundational VM address model; study note: kernel virtual base is fixed at `0xc0000000`.
