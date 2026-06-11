# Research: sources/bpf-next/arch/x86/mm/iomap_32.c

Source group: `group-000949-c05c2368a0db`
Grouped report: `Docs/researches/groups/group-000949-c05c2368a0db_research.md`

## `sources/bpf-next/arch/x86/mm/iomap_32.c`
- Purpose: 32-bit helpers for IO mappings with write-combine support and temporary local PFN mappings.
- Important symbols/config: `is_io_mapping_possible()` blocks >4G mappings on non-PAE 32-bit with 64-bit `phys_addr_t`; `iomap_create_wc()` reserves PAT/memtype state and produces filtered PTE protections; `__iomap_local_pfn_prot()` normalizes non-PAT cache requests to UC-.
- Dependencies/integration/risks/study notes: depends on PAT/memtype reservation (`memtype_reserve_io()`, `__default_kernel_pte_mask`) and local kmap machinery. Main risk is cache-mode mismatch on PAT-disabled systems and silently impossible high-address mappings on non-PAE builds.
