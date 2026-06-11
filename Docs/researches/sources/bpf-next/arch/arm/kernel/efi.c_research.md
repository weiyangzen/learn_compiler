# Research: sources/bpf-next/arch/arm/kernel/efi.c

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/kernel/efi.c`
Purpose: ARM EFI memory mapping and permission finalization. Important symbols/config: page-permission callback `set_permissions()`, `efi_set_mapping_permissions()`, `efi_create_mapping()`, `efi_arch_tables`, `load_cpu_state_table()`, and `arm_efi_init()`. Dependencies/integration: bridges EFI memory descriptors to ARM page mappings and validates firmware CPU state around `ExitBootServices()`. Risks/study: permission tightening only runs when page mappings are guaranteed; section-mapped regions intentionally skip `apply_to_page_range()`.
