# Research: sources/bpf-next/arch/arm/boot/compressed/decompress.c

Source group: `group-000684-b5d90ea8d2ce`
Grouped report: `Docs/researches/groups/group-000684-b5d90ea8d2ce_research.md`

## `sources/bpf-next/arch/arm/boot/compressed/decompress.c`
- Purpose: thin decompression frontend selecting the kernel compression backend and exporting `do_decompress()`.
- Important symbols/config: conditional inclusion of `decompress_inflate.c`, `decompress_unlzo.c`, `decompress_unlzma.c`, `decompress_unxz.c`, `decompress_unlz4.c`; `do_decompress()` delegates to `__decompress`.
- Dependencies/integration: used by `misc.c`; local string helpers are declared manually because this is a freestanding decompressor environment.
- Risks/study notes: XZ path explicitly undefines/restores `memcpy`/`memmove` to avoid KASAN wrapper interference; only one compression backend should be active in practice.
