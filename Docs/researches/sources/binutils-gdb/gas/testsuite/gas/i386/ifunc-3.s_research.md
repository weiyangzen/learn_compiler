# Research: sources/binutils-gdb/gas/testsuite/gas/i386/ifunc-3.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/ifunc-3.s`
Purpose: variant IFUNC relocation test centered on PC-relative expressions (`sym-.`, `sym-start`, `sym-base`) and late definition of `base`. Important symbols/config: IFUNC `bar1`/`bar2`, absolute IFUNC `abs1`, `.size` before/after label bodies, `.equ base,0xabc0`; integration role: checks relocation semantics when IFUNC symbols appear in position-relative arithmetic; risks/study notes: noteworthy for mixing section-relative math with absolute equates, which often exposes special-case relocation handling.
