# Research: sources/bpf-next/drivers/firmware/efi/libstub/zboot-decompress-gzip.c

Source group: `group-001296-1034ce7b47ad`
Grouped report: `Docs/researches/groups/group-001296-1034ce7b47ad_research.md`

## `sources/bpf-next/drivers/firmware/efi/libstub/zboot-decompress-gzip.c`
- Purpose: gzip decompressor backend for EFI zboot images.
- Important symbols/config: embedded inflate sources, static `stream`, `efi_zboot_decompress_init()`, `efi_zboot_decompress()`, `_gzdata_start/_gzdata_end`, `payload_size`.
- Dependencies: zlib inflate workspace and raw DEFLATE stream handling.
- Integration role: selected backend for `zboot.c` when payload compression is gzip.
- Risks/study notes: assumes fixed 10-byte gzip header and no recorded filename; frees workspace on both success and failure paths.
