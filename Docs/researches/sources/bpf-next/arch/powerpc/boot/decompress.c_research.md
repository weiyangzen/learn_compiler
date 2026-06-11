# Research: sources/bpf-next/arch/powerpc/boot/decompress.c

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/decompress.c`
Purpose: pre-boot wrapper around kernel decompression backends. Key symbols: `partial_decompress()`, `flush()`, `print_err()`, globals `decompressed_bytes`, `limit`, `skip`, `output_buffer`; conditional inclusion of `decompress_inflate.c` and `decompress_unxz.c`. Dependencies: build-time `CONFIG_KERNEL_GZIP`/`CONFIG_KERNEL_XZ`, copied decompressor sources, `memcpy`, `printf`. Role: supports probing ELF headers and decompressing either the whole kernel or a skipped subrange. Risks/study: “fake error” abortion is intentional when `limit` is reached; callers must distinguish it from real decompressor errors.
