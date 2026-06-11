# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rmm.s

Source group: `group-000645-8c8841933420`
Grouped report: `Docs/researches/groups/group-000645-8c8841933420_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rmm.s`
- Purpose/integration: Tests parallel halfword subtract/subtract via `Rn = Rx -|- Ry`, including plain cases and later modifier variants `(S)`, `(CO)`, `(SCO)`. The comment explicitly frames these as dual-ALU-style parallel operations rather than scalar ALU instructions.
- Notables/risks/study notes: Key symbols are `-|-` and the carry/saturation modifiers; expected values must be interpreted per halfword lane, not as a single scalar subtraction. Risk centers on lane independence and modifier semantics, especially in the later interleaved sequence where outputs of one step feed another step’s parallel lanes.
