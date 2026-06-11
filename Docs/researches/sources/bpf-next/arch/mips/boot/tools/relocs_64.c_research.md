# Research: sources/bpf-next/arch/mips/boot/tools/relocs_64.c

Source group: `group-000769-25be606c59e3`
Grouped report: `Docs/researches/groups/group-000769-25be606c59e3_research.md`

## `sources/bpf-next/arch/mips/boot/tools/relocs_64.c`
- Purpose: 64-bit instantiation of the shared relocation extractor for MIPS64 ELF.
- Important symbols/configuration: sets `ELF_BITS 64`, `SHT_REL_TYPE SHT_RELA`, `Elf_Rel Elf64_Rela`; defines `Elf64_Mips_Rela` union and custom `ELF_R_SYM`/`ELF_R_TYPE` accessors for MIPS64 packed relocation info.
- Integration: produces `process_64()` for ELFCLASS64 kernels while reusing the common parser/encoder logic.
- Risks/study notes: the packed MIPS64 relocation format is a special ABI point here; only the primary relocation type is surfaced through `ELF_R_TYPE`.
