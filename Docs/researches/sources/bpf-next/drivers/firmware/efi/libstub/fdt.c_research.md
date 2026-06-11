# Research: sources/bpf-next/drivers/firmware/efi/libstub/fdt.c

Source group: `group-001296-1034ce7b47ad`
Grouped report: `Docs/researches/groups/group-001296-1034ce7b47ad_research.md`

## `sources/bpf-next/drivers/firmware/efi/libstub/fdt.c`
- Purpose: build or update a device tree for EFI-booted kernels, embed command line and EFI memory-map metadata, then exit boot services and optionally install the runtime virtual map.
- Important symbols/config: `update_fdt()`, `update_fdt_memmap()`, `allocate_new_fdt_and_exit_boot()`, `efi_boot_kernel()`, `get_fdt()`, `MAX_FDT_SIZE`.
- Dependencies: `libfdt`, `efi_alloc_virtmap()`, `efi_get_virtmap()`, `efi_exit_boot_services()`, secure-boot policy, optional `dtb=` loader, RNG for `kaslr-seed`.
- Integration role: main arm/riscv path from EFI world into FDT-based kernel entry; writes placeholder `/chosen/linux,uefi-*` properties before final in-place fixup with the last boot memory map.
- Risks/study notes: command-line `dtb=` is intentionally ignored under Secure Boot; FDT reserve map is wiped because EFI memory map becomes authoritative; failure after `ExitBootServices()` but before `SetVirtualAddressMap()` is signaled by writing `U64_MAX` into runtime `virt_addr` fields.
