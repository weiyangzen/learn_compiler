# Research: sources/binutils-gdb/elfcpp/mips.h

Source group: `group-000169-90ec7380e1b3`
Grouped report: `Docs/researches/groups/group-000169-90ec7380e1b3_research.md`

## `sources/binutils-gdb/elfcpp/mips.h`
- Purpose: MIPS-specific ELF metadata: relocation numbers, `e_flags` bit definitions, ABI flag values, object attribute tags, `st_other` encodings, and a few query helpers.
- Important symbols: `R_MIPS_*`, `R_MICROMIPS_*`, `EF_MIPS_*`, ABI flag enums (`AFL_*`), object attribute tags/values (`Tag_GNU_MIPS_*`, `Val_GNU_MIPS_*`), TLS offsets, and helper predicates like `elf_st_is_mips16`, `abi_n32`, `r6_isa`, `is_micromips`.
- Dependencies: uses generic ELF typedefs/constants from `elfcpp`; comments reference psABI docs.
- Integration role: supplements generic ELF parsing with MIPS ABI interpretation, especially around `e_flags`, TLS, microMIPS/MIPS16 symbol tagging, and non-generic relocation spaces.
- Risks: the helper functions in this header are defined with external linkage but are not marked `inline`; included from multiple translation units, that is an ODR/linkage hazard in C++. There are also many alias/overlap cases between 32/64-bit names and historic constants, so consumers need to know which ABI variant they are decoding.
- Study notes: MIPS is the richest architecture header in this subset; the visible helpers suggest downstream code often branches on `e_flags` and `st_other`, not just relocation numbers.
