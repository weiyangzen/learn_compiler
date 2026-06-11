# Research: sources/binutils-gdb/bfd/cpu-i386.c

Source group: `group-000094-be7a318e365e`
Grouped report: `Docs/researches/groups/group-000094-be7a318e365e_research.md`

## `sources/binutils-gdb/bfd/cpu-i386.c`
Purpose: x86/x86-64 arch metadata plus padding-fill logic and compatibility rules. Important symbols: `bfd_i386_compatible`, `bfd_arch_i386_fill`, `bfd_arch_i386_short_nop_fill`, `bfd_arch_i386_long_nop_fill`, and the arch chain covering `i386`, `x86-64`, `x64-32`, `i8086`, and Intel-syntax variants. Dependencies/integration: uses `libiberty` `ARRAY_SIZE`; the fill callbacks provide linker section padding bytes, including multi-byte NOP sequences for code. Risks/study notes: compatibility rejects mixing `x64_32` and `x86_64`, and padding behavior depends on which arch entry was selected, so codegen differences can show up just from architecture choice.
