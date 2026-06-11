# Research: sources/bpf-next/arch/arm/vdso/vdsomunge.c

Source group: `group-000719-eafda8c6c35e`
Grouped report: `Docs/researches/groups/group-000719-eafda8c6c35e_research.md`

## `sources/bpf-next/arch/arm/vdso/vdsomunge.c`
- Host-side ELF rewriter that copies a 32-bit ARM shared object and clears `EF_ARM_ABI_FLOAT_SOFT` if present, while rejecting hard-float-tagged or unsupported binaries.
- Important symbols/functions: `read_elf_word/half`, `write_elf_word`, `cleanup`, and direct `Elf32_Ehdr` validation. This is ABI tooling rather than runtime code; the risk is narrow but critical, since wrong endianness/class handling or header corruption would produce an unusable vDSO.
