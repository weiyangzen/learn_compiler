# Research: sources/bpf-next/arch/x86/platform/efi/efi.c

Source group: `group-000952-ebec6a74344b`
Grouped report: `Docs/researches/groups/group-000952-ebec6a74344b_research.md`

## `sources/bpf-next/arch/x86/platform/efi/efi.c`
- Purpose: common x86 EFI core: system/config table parsing, EFI memmap import/cleanup, E820 interaction, runtime-region selection, and transition into virtual runtime mode.
- Important symbols: `efi_init()`, `efi_memblock_x86_reserve_range()`, `efi_clean_memmap()`, `efi_remove_e820_mmio()`, `efi_systab_init()`, `efi_config_init()`, `should_map_region()`, `efi_map_regions()`, `__efi_enter_virtual_mode()`, and sysfs attribute exposure for key EFI table addresses.
- Dependencies/config: EFI core, memblock, E820, runtime-support checks, `efi_map_region()`/page-table hooks from arch-specific files, optional UV/RCI2/MOK/COCO/UNACCEPTED table GUID handling.
- Integration role: converts firmware-provided EFI state into Linux-internal tables and decides whether/how runtime services stay usable after boot.
- Risks/study notes: the file deliberately removes large `EfiMemoryMappedIO` ranges from E820 to keep PCI space allocatable, which is subtle but PCI-relevant. Runtime mapping policy differs between 32-bit, 64-bit, mixed mode, and kexec handoff.
