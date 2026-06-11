# Research: sources/binutils-gdb/include/elf/avr.h

Source group: `group-000480-6078ca59446e`
Grouped report: `Docs/researches/groups/group-000480-6078ca59446e_research.md`

## `sources/binutils-gdb/include/elf/avr.h`
Purpose: AVR ELF target header defining machine sub-IDs in `e_flags` and the AVR relocation enum. Important symbols are `EF_AVR_MACH`, `EF_AVR_LINKRELAX_PREPARED`, machine codes like `E_AVR_MACH_AVR5`/`E_AVR_MACH_XMEGA7`, and relocation IDs such as `R_AVR_LO8_LDI_*`, `R_AVR_CALL`, `R_AVR_DIFF*`, and `R_AVR_LDS_STS_16`. Dependencies/integration: depends on `elf/reloc-macros.h`; backends use the flags to select MCU family/relaxation behavior and the enum to decode relocation records. Risks/study notes: the link-relaxation bit changes linker expectations, and many relocations encode instruction-fragment semantics rather than plain widths, so numeric width alone is not enough to understand them.
