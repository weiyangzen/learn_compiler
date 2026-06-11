# Research: sources/bpf-next/arch/x86/platform/efi/quirks.c

Source group: `group-000953-a64d2a2a0611`
Grouped report: `Docs/researches/groups/group-000953-a64d2a2a0611_research.md`

## `sources/bpf-next/arch/x86/platform/efi/quirks.c`
Central x86 EFI quirk layer: variable-store safety (`EFI_MIN_RESERVE`, `efi_query_variable_store()`), boot-services memory reservation/freeing, config-table reuse for kexec, Quark capsule-header handling, and graceful shutdown of broken EFI runtime services on page fault. Key dependencies are global `efi` ops, EFI memmap helpers, `e820`, `memblock`, ACPI state, and x86 reboot/runtime glue; integration is early-boot and post-`SetVirtualAddressMap()` lifecycle management. Main risks are firmware-specific assumptions, destructive consequences if boot-services ranges are mis-tagged or freed incorrectly, and the intentional infinite sleep path in `efi_crash_gracefully_on_page_fault()` once runtime services are disabled.
