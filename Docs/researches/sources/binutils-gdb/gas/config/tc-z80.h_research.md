# Research: sources/binutils-gdb/gas/config/tc-z80.h

Source group: `group-000206-b8428cad499d`
Grouped report: `Docs/researches/groups/group-000206-b8428cad499d_research.md`

## `sources/binutils-gdb/gas/config/tc-z80.h`
Header glue for the Z80 backend: it selects `bfd_arch_z80`, default ELF format outside COFF, little-endian byte emission, custom expression initialization with backend-owned `X_md`, Z80-specific line hooks/fixup creation, local-label policy, colonless-label runtime hook, and DWARF/CFI integration. It depends on generic GAS hook macros and on implementations in `tc-z80.c`. Risk is mostly semantic: many generic behaviors are overridden by macros, so parser/reloc behavior is controlled indirectly and can be easy to miss when debugging backend issues.
