# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/undefweak-overflow.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/undefweak-overflow.s`
Large matrix of branches, jumps, `lwpc/ldpc`, `gp_rel`, and microMIPS/mips16 transitions against undefined weak `foo`. Purpose is ensuring undefined weak references are not treated as overflow. Study architecture-mode-specific branch encodings.
