# Research: sources/bpf-next/include/linux/efi.h

Source group: `group-003755-b76eda84cea8`
Grouped report: `Docs/researches/groups/group-003755-b76eda84cea8_research.md`

## `sources/bpf-next/include/linux/efi.h`
Kernel-wide EFI interface header. It defines core ABI types (`efi_status_t`, `efi_guid_t`, `efi_memory_desc_t`, `efi_system_table_t`, `efi_runtime_services_t`), firmware status codes, memory types/attributes, variable attributes, device-path structs, capsule/authentication structs, and a very large GUID catalog used to locate config tables and protocols. Integration is broad: architecture code, EFI runtime wrappers, variable services, memory-map parsing, secure boot, TPM/event log, memreserve, and capsule update paths all share the global `efi` state and helper macros like `efi_memdesc_ptr()`, `for_each_efi_memory_desc()`, `efi_enabled()`, and `efi_call_virt_pointer()`. Key configuration splits are `CONFIG_EFI`, `CONFIG_X86`, `CONFIG_EFI_ESRT`, `CONFIG_EFI_CAPSULE_LOADER`, `CONFIG_LOAD_UEFI_KEYS`, `CONFIG_EFI_EMBEDDED_FIRMWARE`, and `CONFIG_XEN_EFI`, each switching real implementations to stubs. Main risks are ABI/layout sensitivity (`__efiapi`, mixed 32/64-bit tables, packed capsule/image structs, GUID alignment), calling-runtime-services context requirements, and the fact that many helpers assume boot-time-only or runtime-lock discipline rather than enforcing it.
