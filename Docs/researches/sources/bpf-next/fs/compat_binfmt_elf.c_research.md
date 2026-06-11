# Research: sources/bpf-next/fs/compat_binfmt_elf.c

Source group: `group-003557-675785afdc19`
Grouped report: `Docs/researches/groups/group-003557-675785afdc19_research.md`

## `sources/bpf-next/fs/compat_binfmt_elf.c`
Purpose: builds the 32-bit compatibility ELF loader/core-dump path by macro-specializing `binfmt_elf.c`. Important configuration is entirely macro-based: 32-bit ABI type remapping (`elf32_*`, `compat_*` note types), compat arch hooks (`compat_elf_check_arch`, `COMPAT_START_THREAD`, `COMPAT_ARCH_SETUP_ADDITIONAL_PAGES`, etc.), and renamed local symbols like `compat_elf_format`. Dependency is the shared implementation in `binfmt_elf.c` plus arch-provided compat macros from `asm/elf.h`. Integration role: avoids code duplication while producing a distinct compat ABI implementation; study note is that correctness depends heavily on arch macro coverage.
