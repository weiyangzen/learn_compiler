# Research: sources/bpf-next/arch/x86/mm/ioremap.c

Source group: `group-000949-c05c2368a0db`
Grouped report: `Docs/researches/groups/group-000949-c05c2368a0db_research.md`

## `sources/bpf-next/arch/x86/mm/ioremap.c`
- Purpose: core x86 ioremap/iounmap implementation, including memtype reservation, encryption-aware MMIO mapping, early fixmap-backed ioremap, and `/dev/mem` helper remaps.
- Important symbols/config: `__ioremap_caller()` is the main path; it validates ranges, rejects live RAM, aligns mappings, reserves memtype, selects encrypted/decrypted `PAGE_KERNEL_IO` protections, allocates a `vm_struct`, and installs mappings with `ioremap_page_range()`. Also defines `ioremap*()` variants, `iounmap()`, early helpers `early_ioremap_init()`/`__early_set_fixmap()`, and AMD memory-encryption-specific `early_memremap_*()` and policy callbacks under `CONFIG_AMD_MEM_ENCRYPT`.
- Dependencies/integration/risks/study notes: integrates with PAT (`memtype_reserve*`), vmalloc space, EFI memory typing, SEV/TDX/private-MMIO policy, mmiotrace hooks, KMSAN, and fixmap boot mappings. Main risks are attribute conflicts between direct map and ioremap aliases, mistaken RAM remaps, and encryption-policy bugs for setup/EFI/persistent memory. Study `__ioremap_check_mem()` before `__ioremap_caller()`.
