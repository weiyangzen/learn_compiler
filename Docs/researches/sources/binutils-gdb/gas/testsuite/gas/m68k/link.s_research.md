# Research: sources/binutils-gdb/gas/testsuite/gas/m68k/link.s

Source group: `group-000254-aea664fd4643`
Grouped report: `Docs/researches/groups/group-000254-aea664fd4643_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/m68k/link.s`
- Purpose: boundary test for the `link` instruction’s displacement operand encoding.
- Important symbols: single global label `foo`.
- Key instructions/configuration: tests `link %a6,&imm` at `0`, `-4`, `-0x7fff`, `-0x8000`, `-0x8001`, `0x7fff`, `0x8000`, and `0x8001`, followed by `nop`.
- Dependencies: depends on GAS selecting the correct `link` form for the active m68k ISA and correctly parsing `&` immediates.
- Integration role: protects short-vs-extended displacement selection around signed 16-bit boundaries.
- Risks/study notes: the interesting cases are exactly `-0x8000/0x7fff` versus `-0x8001/0x8000`; off-by-one or sign-extension bugs would surface here.
