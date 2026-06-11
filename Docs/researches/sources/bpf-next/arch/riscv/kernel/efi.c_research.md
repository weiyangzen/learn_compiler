# Research: sources/bpf-next/arch/riscv/kernel/efi.c

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/efi.c`
- Purpose: maps EFI runtime regions with appropriate R/W/X permissions and adjusts them based on EFI memory attributes.
- Important symbols: `efimem_to_pgprot_map()`, `efi_create_mapping()`, `efi_set_mapping_permissions()`.
- Dependencies: EFI memory map attributes, page table helpers, `apply_to_page_range()`.
- Integration role: RISC-V backend for generic EFI runtime mapping setup.
- Risks: maps one page at a time; permission fixing assumes mappings came from `efi_create_mapping()` and are therefore page-granular.
- Study notes: only `EFI_RUNTIME_SERVICES_CODE` can remain executable; non-runtime code and XP-marked regions lose execute permission.
