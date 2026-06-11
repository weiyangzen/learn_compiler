# Research: sources/binutils-gdb/sim/testsuite/bfin/c_brcc_kills_dhits.s

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_brcc_kills_dhits.s`
Purpose: Large regression that conditional branches kill many following instruction classes on a data-hit path. Key items: two phases of killed instructions, covering ALU, DSP MAC/ALU/shift, reg moves, sysreg moves, and DSP load/store; invariant checks before and after. Integration role: broad annulment semantics across multiple pipelines. Risks/study notes: this is a major umbrella regression; the killed-instruction comments are the primary specification.
