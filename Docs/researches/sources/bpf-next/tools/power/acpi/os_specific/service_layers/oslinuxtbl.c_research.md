# Research: sources/bpf-next/tools/power/acpi/os_specific/service_layers/oslinuxtbl.c

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/acpi/os_specific/service_layers/oslinuxtbl.c`
Purpose: Linux-specific ACPICA OSL for discovering, mapping, listing, and copying ACPI tables from firmware memory or sysfs table override directories.

Important symbols/configuration: global table state includes `gbl_rsdp`, `gbl_fadt`, `gbl_rsdt`, `gbl_xsdt`, table-address globals, and a linked list of `osl_table_info`; table sources are `STATIC_TABLE_DIR`, `DYNAMIC_TABLE_DIR`, and EFI systab `EFI_SYSTAB`; public ACPICA hooks are `acpi_os_get_table_by_address()`, `acpi_os_get_table_by_name()`, and `acpi_os_get_table_by_index()`.

Dependencies: `acpidump.h`, ACPICA table helpers like `ap_get_table_length()` and checksum validation, directory iteration APIs from the companion OSL files, and low-level memory mapping via `acpi_os_map_memory()`.

Integration role: core data-acquisition layer for `acpidump`, abstracting BIOS memory vs Linux customized-table files while normalizing table instances and addresses.

Risks/study notes: extensive mutable global state means initialization/order matter; instance assignment for duplicate signatures is heuristic and may warn/renumber mismatches; many paths return `AE_LIMIT` for “not found/no more instances,” so callers must distinguish it carefully from true errors; fixed `PATH_MAX 256` can be tight; table enumeration trusts firmware/sysfs metadata heavily.
