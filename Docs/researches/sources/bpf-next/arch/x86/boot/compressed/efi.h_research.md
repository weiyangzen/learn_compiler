# Research: sources/bpf-next/arch/x86/boot/compressed/efi.h

Source group: `group-000900-30d3b435827e`
Grouped report: `Docs/researches/groups/group-000900-30d3b435827e_research.md`

## `sources/bpf-next/arch/x86/boot/compressed/efi.h`
- Purpose: compressed-boot-local EFI type definitions and GUID constants, isolated from kernel proper EFI namespaces.
- Important symbols/configuration: `efi_guid_t`, `EFI_GUID()`, `ACPI_TABLE_GUID`, `ACPI_20_TABLE_GUID`, `LINUX_EFI_UNACCEPTED_MEM_TABLE_GUID`, `efi_*_table_*` structs, `efi_unaccepted_memory`, `efi_soft_reserve_enabled()`.
- Dependencies/integration: consumed by compressed ACPI, EFI, and unaccepted-memory code; explicitly errors if kernel proper EFI headers leaked in.
- Integration role: defines the ABI layout for early raw parsing of EFI system/config tables in the decompressor.
- Risks: structure layout must exactly match firmware ABI; mixed 32/64-bit handling is manual.
- Study notes: `efi_guidcmp()` delegates to `memcmp`; the `efi_soft_reserve_enabled()` API is stubbed out unless `CONFIG_EFI`.
