# Research: sources/bpf-next/arch/mips/boot/tools/relocs_32.c

Source group: `group-000769-25be606c59e3`
Grouped report: `Docs/researches/groups/group-000769-25be606c59e3_research.md`

## `sources/bpf-next/arch/mips/boot/tools/relocs_32.c`
- Purpose: 32-bit instantiation of the shared relocation extractor.
- Important symbols/configuration: sets `ELF_BITS 32`, `ELF_MACHINE EM_MIPS`, `SHT_REL_TYPE SHT_REL`, `Elf_Rel ElfW(Rel)`, ELF32 access macros, then includes `relocs.c`.
- Integration: produces `process_32()` from the shared implementation for ELFCLASS32 MIPS kernels.
- Risks/study notes: inclusion-based code generation means bugs in `relocs.c` affect both variants; 32-bit path expects REL, not RELA.
