# Research: sources/binutils-gdb/ld/testsuite/ld-tic6x/mvk-reloc-global-rel.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/mvk-reloc-global-rel.s`
C6x relocation corpus for `mvk`/`mvkl` against global symbols in a reduced/relative case. It covers `mvkl` on 32-bit-ish globals and `mvk` on 16-bit signed boundary cases (`sffff8000`, `s0-0x8000`, `s7fff`). Integration is immediate relocation encoding/overflow behavior. Study note: lack of `mvkh` is the main distinction from the full variant.
