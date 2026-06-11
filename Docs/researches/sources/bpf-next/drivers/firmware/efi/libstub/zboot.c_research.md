# Research: sources/bpf-next/drivers/firmware/efi/libstub/zboot.c

Source group: `group-001296-1034ce7b47ad`
Grouped report: `Docs/researches/groups/group-001296-1034ce7b47ad_research.md`

## `sources/bpf-next/drivers/firmware/efi/libstub/zboot.c`
- Purpose: EFI entry for compressed kernel images: parse cmdline, allocate target image memory, decompress payload, then run shared stub logic.
- Important symbols/config: `efi_zboot_entry()`, `alloc_preferred_address()`, weak `efi_cache_sync_image()`, `alloc_primary_display()`.
- Dependencies: loaded-image protocol, command-line handler, decompressor backend, random allocator/RNG, shared `efi_stub_common()`.
- Integration role: bridges zboot image format to the normal stub flow after decompression.
- Risks/study notes: if no preferred address is available, physical KASLR depends on RNG and `efi_nokaslr`; image buffer is freed on return, so successful paths must transfer control before that matters.
