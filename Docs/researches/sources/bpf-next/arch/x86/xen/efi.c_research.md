# Research: sources/bpf-next/arch/x86/xen/efi.c

Source group: `group-000955-3f019cfa9839`
Grouped report: `Docs/researches/groups/group-000955-3f019cfa9839_research.md`

## `sources/bpf-next/arch/x86/xen/efi.c`
- Purpose: synthesizes a Linux-visible EFI system table/runtime view for Xen guests using Xen firmware/platform hypercalls.
- Important symbols: `xen_efi_probe()`, `xen_efi_get_secureboot()`, `xen_efi_init()`, and static `efi_systab_xen`.
- Behavior: probes Xen for EFI config tables, vendor string, firmware revision, and runtime version; calls `xen_efi_runtime_setup()`; then populates `boot_params->efi_info` and EFI flags. Secure Boot status is derived via `efi_get_secureboot_mode()` plus a Xen-exposed runtime variable check for `MokSBStateRT`.
- Dependencies/integration: depends on Xen platform ops, EFI helpers, `boot_params`, and is invoked from Xen PV/PVH init paths.
- Risks: much of the system table is synthetic or marked invalid because console/boot/runtime services are not directly used under Xen; callers must rely only on the populated subset. EFI address fields are written as physical addresses, so layout assumptions matter.
- Study notes: `xen_efi_probe()` only succeeds in the initial domain and when Xen reports EFI firmware support.
