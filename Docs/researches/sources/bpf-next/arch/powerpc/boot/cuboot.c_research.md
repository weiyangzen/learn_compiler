# Research: sources/bpf-next/arch/powerpc/boot/cuboot.c

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/cuboot.c`
Purpose: shared old-U-Boot bootstrap logic. Key symbols: `cuboot_init()` populates `loader_info` from incoming registers and initializes the simple allocator below end-of-wrapper memory. Dependencies: linker symbols `_end`, global `loader_info`, `simple_alloc_init()`. Role: common substrate used by `CUBOOT_INIT()` wrappers before board-specific fixups. Risks/study: assumes register convention `r4..r7` contain initrd/cmdline bounds and reserves a fixed 1 MiB tail from available RAM.
