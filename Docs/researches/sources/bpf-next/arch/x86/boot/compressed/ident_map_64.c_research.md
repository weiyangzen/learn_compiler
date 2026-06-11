# Research: sources/bpf-next/arch/x86/boot/compressed/ident_map_64.c

Source group: `group-000900-30d3b435827e`
Grouped report: `Docs/researches/groups/group-000900-30d3b435827e_research.md`

## `sources/bpf-next/arch/x86/boot/compressed/ident_map_64.c`
- Purpose: builds and mutates temporary identity-mapped page tables used by the 64-bit decompressor, including page-fault-driven population and SEV/SNP encryption-state adjustments.
- Important symbols/configuration: `kernel_add_identity_map()`, `initialize_identity_maps()`, `set_page_decrypted()`, `set_page_encrypted()`, `set_page_non_present()`, `do_boot_page_fault()`, `do_boot_nmi_trap()`; globals `mapping_info`, `pgt_data`, `top_level_pgt`, `physical_mask`.
- Dependencies/integration: includes `../../mm/ident_map.c`, uses page-table types/macros, CR3 helpers, `boot_params_ptr`, command-line pointer mapping, SEV/SNP hooks, and early IDT fault handlers.
- Integration role: supplies the minimal MMU management that lets the decompressor safely touch boot params, command line, setup_data, and newly faulted pages before the final kernel takes over.
- Risks: page-table allocation space is finite (`BOOT_PGT_SIZE` with warning threshold); changing encryption attributes requires cache/TLB sequencing and SNP RMP state changes; fault handler only tolerates a narrow class of #PFs.
- Study notes: if startup already used `_pgtable`, this code appends to it instead of replacing it; page faults on GHCB pages are treated as fatal.
