# Research: sources/bpf-next/drivers/firmware/efi/libstub/zboot-decompress-zstd.c

Source group: `group-001296-1034ce7b47ad`
Grouped report: `Docs/researches/groups/group-001296-1034ce7b47ad_research.md`

## `sources/bpf-next/drivers/firmware/efi/libstub/zboot-decompress-zstd.c`
- Purpose: zstd decompressor backend for EFI zboot images.
- Important symbols/config: workspace globals `wksp_size`/`wksp`, `efi_zboot_decompress_init()`, `efi_zboot_decompress()`.
- Dependencies: zstd decompressor context/workspace APIs and embedded payload symbols.
- Integration role: alternative backend used by `zboot.c` for zstd-compressed payloads.
- Risks/study notes: input length subtracts 4 trailing bytes from payload blob; error reporting uses `zstd_get_error_code()`.
