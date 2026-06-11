# Research: sources/bpf-next/lib/decompress_unlzo.c

Source group: `group-003968-70edf319f575`
Grouped report: `Docs/researches/groups/group-003968-70edf319f575_research.md`

## `sources/bpf-next/lib/decompress_unlzo.c`
- Purpose: LZO/LZOP decompressor wrapper for kernel and initramfs use.
- Important symbols: `parse_header`, `unlzo`, `lzop_magic`, and size constants `LZO_BLOCK_SIZE`, `HEADER_SIZE_MIN/MAX`.
- Dependencies/configuration: `STATIC` includes `lzo/lzo1x_decompress_safe.c`; otherwise uses `<linux/decompress/unlzo.h>` and `<linux/lzo.h>`.
- Integration role: parses the lzop header, then iterates over block headers containing uncompressed/compressed sizes and checksums, handling uncompressed blocks with `memcpy()` and compressed blocks with `lzo1x_decompress_safe()`.
- Risks/study notes: header parsing is intentionally partial and only enough to skip metadata; streaming mode copies leftover unread bytes manually to avoid a `memmove()` dependency in preboot environments.
