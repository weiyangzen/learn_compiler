# Research: sources/elfutils/tests/test-manyfuncs.c

Source group: `group-004730-a8730a550c19`
Grouped report: `Docs/researches/groups/group-004730-a8730a550c19_research.md`

## `sources/elfutils/tests/test-manyfuncs.c`
Purpose: deep stress test for extended section counts and `SHT_SYMTAB_SHNDX` handling. Important symbols are `check_elf`, `elf_update(ELF_C_NULL)` on read-only handles, `elf_getshdrnum`, `elf_getshdrstrndx`, `elf_scnshndx`, `gelf_getsymshndx`, and the `YZSYMCNT` invariant over `[yz]ddddd` function symbols mapped back to section names. Integration role is regression coverage for libelf behavior once `Elf_Half`-bounded fields overflow into extended encodings; risks are strong assumptions about fixture naming conventions and potential platform-specific allowance for `.opd` on PPC ELFv1.
