# Research: sources/bpf-next/arch/powerpc/boot/fixup-headers.sed

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/fixup-headers.sed`
Purpose: build-time sed script that rewrites copied decompressor sources/headers to fit bootwrapper constraints. Key transformations: removes `linux/decompress/mm.h`, rewrites zlib include paths, maps `linux/kernel.h` to `stddef.h`, strips `__used`, rewrites other `<linux/...>` includes. Dependencies: decompressor copy step. Role: keeps decompression sources self-contained in pre-boot build. Risks/study: brittle to upstream include layout changes.
