# Research: sources/bpf-next/arch/powerpc/boot/elf_util.c

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/elf_util.c`
Purpose: validate and extract load metadata from ELF32/ELF64 kernel images. Key symbols: `parse_elf64()`, `parse_elf32()`. Dependencies: `elf.h`, endianness chosen at compile time for ELF64 and fixed big-endian for ELF32 PPC. Role: used by `main.c` before allocating/decompressing the kernel payload. Risks/study: only the first `PT_LOAD` segment is considered, which matches the boot image format assumption but is not a general ELF loader.
