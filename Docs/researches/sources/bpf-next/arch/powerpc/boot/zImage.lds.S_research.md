# Research: sources/bpf-next/arch/powerpc/boot/zImage.lds.S

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/zImage.lds.S`
Purpose: primary linker script for bootwrapper images. Key symbols: output arch selection, dynamic sections, GOT/TOC handling for PPC64, embedded blob sections for DTB/vmlinux/initrd/ESM, `_start`/`_end` markers. Dependencies: `asm-generic/vmlinux.lds.h`, build config `CONFIG_PPC64_BOOT_WRAPPER`. Role: defines the runtime memory image consumed by boot code and host packaging tools. Risks/study: section ordering and alignment directly affect embedded payload discovery and relocations.
