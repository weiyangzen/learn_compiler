# Research: sources/bpf-next/drivers/firmware/efi/libstub/arm64.c

Source group: `group-001295-769f412f61fb`
Grouped report: `Docs/researches/groups/group-001295-769f412f61fb_research.md`

## `sources/bpf-next/drivers/firmware/efi/libstub/arm64.c`
- Purpose: arm64 stub runtime behavior: broken-firmware detection for `SetVirtualAddressMap()`, granule support checks, cache sync after relocation, and final kernel entry jump.
- Important symbols: `system_needs_vamap()`, `check_platform_features()`, `efi_cache_sync_image()`, `primary_entry_offset()` (`__weak` default), `efi_enter_kernel()`.
- Dependencies: SMBIOS record/string helpers, CPU ID register reads, cache maintenance ops, image remapping.
- Integration role: arm64 policy/quirk layer around the common stub path.
- Risks: firmware quirk detection is based on SMBIOS type 4 contents and SoC IDs visible here; false negatives would keep `efi_novamap` enabled on broken systems. Cache sync behavior varies with `CONFIG_ARM64_WORKAROUND_CLEAN_CACHE`.
