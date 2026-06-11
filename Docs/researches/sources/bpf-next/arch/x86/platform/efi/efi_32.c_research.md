# Research: sources/bpf-next/arch/x86/platform/efi/efi_32.c

Source group: `group-000952-ebec6a74344b`
Grouped report: `Docs/researches/groups/group-000952-ebec6a74344b_research.md`

## `sources/bpf-next/arch/x86/platform/efi/efi_32.c`
- Purpose: 32-bit x86 implementation of EFI region mapping and `SetVirtualAddressMap()` support.
- Important symbols: `efi_map_region()`, `efi_set_virtual_address_map()`, no-op page-table helpers, and `efi_runtime_update_mappings()` which marks runtime code executable when NX is available.
- Dependencies/config: `ioremap_cache`, page attribute helpers, low-level CR3/GDT switching, assembly stub `efi_call_svam`, and EFI runtime descriptors.
- Integration role: supplies the architecture-specific half of common EFI virtual-mode entry for i386 kernels.
- Risks/study notes: most page-table helpers are stubs because 32-bit uses simpler existing mappings; the critical path is the temporary switch to `initial_page_table` plus flat physical-mode EFI invocation.
