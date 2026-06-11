# Research: sources/bpf-next/drivers/firmware/efi/libstub/loongarch.c

Source group: `group-001296-1034ce7b47ad`
Grouped report: `Docs/researches/groups/group-001296-1034ce7b47ad_research.md`

## `sources/bpf-next/drivers/firmware/efi/libstub/loongarch.c`
- Purpose: LoongArch EFI boot implementation: runtime-map setup, boot-services exit, direct-map CSR setup, and jump to kernel.
- Important symbols/config: `check_platform_features()`, `efi_cache_sync_image()`, `exit_boot_func()`, weak `kernel_entry_address()`, `efi_boot_kernel()`.
- Dependencies: `efi_alloc_virtmap()`, `efi_get_virtmap()`, `efi_exit_boot_services()`, runtime `set_virtual_address_map`, LoongArch CSR writes.
- Integration role: arch-specific handoff after common stub prep; unlike FDT path, it passes `(efi, cmdline, systab)` directly to a typed kernel entry.
- Risks/study notes: return value of `set_virtual_address_map()` is ignored; `efi_novamap` is forcibly cleared before EBS, so this path always tries to install runtime mappings.
