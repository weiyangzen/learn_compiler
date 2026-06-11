# Research: sources/bpf-next/arch/powerpc/boot/main.c

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/main.c`
Purpose: central bootwrapper control flow. Key symbols: `prep_kernel()`, `prep_initrd()`, `prep_esm_blob()`, `prep_cmdline()`, global `platform_ops/dt_ops/console_ops/loader_info`, and `start()`. Dependencies: decompression, ELF parsing, allocator, console, DT ops, linker sections for kernel/DT/initrd/ESM. Role: imports loader command line, runs platform fixups, ensures `/chosen`, allocates/decompresses kernel, relocates initrd/ESM blob if needed, finalizes the DT, closes console, and jumps to the kernel entry with either flat tree or OF args. Risks/study: relocation logic assumes the decompressed kernel will occupy low memory up to `vmlinux.size`; several failure paths are fatal by design because there is no recovery environment.
