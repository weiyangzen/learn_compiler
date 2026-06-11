# Research: sources/bpf-next/arch/x86/boot/compressed/efi.c

Source group: `group-000900-30d3b435827e`
Grouped report: `Docs/researches/groups/group-000900-30d3b435827e_research.md`

## `sources/bpf-next/arch/x86/boot/compressed/efi.c`
- Purpose: early EFI helpers for the compressed boot environment: detect EFI type, locate the system table and config table, and search vendor tables by GUID.
- Important symbols/configuration: `efi_get_type()`, `efi_get_system_table()`, `efi_get_conf_table()`, `efi_find_vendor_table()`, `get_kexec_setup_data()`.
- Dependencies/integration: uses `struct boot_params`, `efi_info`, `efi_setup_data`, `setup_data`, GUID helpers from `efi.h`; called by compressed ACPI and unaccepted-memory code.
- Integration role: provides the decompressor’s EFI namespace and accessors without including full kernel EFI headers.
- Risks: pointer trust is high; kexec setup-data walking assumes well-formed linked list; x86_32 explicitly degrades to non-EFI if critical tables are above 4GB.
- Study notes: kexec may override config table location through `SETUP_EFI`; callers often treat EFI errors as soft fallback conditions, not fatal boot failures.
