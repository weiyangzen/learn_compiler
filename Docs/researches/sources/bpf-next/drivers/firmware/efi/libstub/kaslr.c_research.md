# Research: sources/bpf-next/drivers/firmware/efi/libstub/kaslr.c

Source group: `group-001296-1034ce7b47ad`
Grouped report: `Docs/researches/groups/group-001296-1034ce7b47ad_research.md`

## `sources/bpf-next/drivers/firmware/efi/libstub/kaslr.c`
- Purpose: obtain physical KASLR seed and relocate the kernel image to a randomized or fallback safe address.
- Important symbols/config: `efi_kaslr_get_phys_seed()`, `check_image_region()`, `efi_kaslr_relocate_kernel()`.
- Dependencies: RNG protocol, loaded-image-fixed protocol, memory-map fetch, random allocator, page allocator, `efi_remap_image()`, `efi_icache_sync()`.
- Integration role: shared relocation engine for arch stubs that support physical-image movement under EFI.
- Risks/study notes: if RNG is unavailable or image placement is fixed, KASLR is disabled globally; `check_image_region()` specifically detects bootloaders that mishandle BSS coverage; fallback may execute in place only if alignment and allocation-limit checks pass.
