# Research: sources/bpf-next/drivers/firmware/efi/libstub/efi-stub.c

Source group: `group-001296-1034ce7b47ad`
Grouped report: `Docs/researches/groups/group-001296-1034ce7b47ad_research.md`

## `sources/bpf-next/drivers/firmware/efi/libstub/efi-stub.c`
- Purpose: shared non-x86 stub flow for arm/arm64/riscv-style EFI entry, display setup, runtime-map planning, initrd/random/eventlog prep, and kernel boot dispatch.
- Important symbols/config: `EFI_RT_VIRTUAL_BASE`, optional `EFI_RT_VIRTUAL_OFFSET`, `virtmap_base`, `flat_va_mapping`; `efi_handle_cmdline()`, `efi_stub_common()`, `efi_alloc_virtmap()`, `efi_get_virtmap()`.
- Dependencies: `efi_convert_cmdline()`, `efi_parse_options()`, graphics setup, initrd loading, RNG seed collection, runtime-properties config table, `efi_boot_kernel()`.
- Integration role: prepares common pre-boot environment and computes virtual mappings for `SetVirtualAddressMap()` consumers; arch-specific files supply `efi_boot_kernel()` and platform checks.
- Risks/study notes: runtime-map generation mutates `virt_addr` in-place in the memory map; `efi_novamap` short-circuits copying runtime descriptors; mapping alignment logic is tuned for mixed 4K/64K page-size kexec compatibility.
