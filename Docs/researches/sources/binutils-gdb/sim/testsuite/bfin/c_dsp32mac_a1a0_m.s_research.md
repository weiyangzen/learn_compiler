# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_a1a0_m.s

Source group: `group-000645-8c8841933420`
Grouped report: `Docs/researches/groups/group-000645-8c8841933420_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_a1a0_m.s`
- Purpose/integration: Mix-mode-centric accumulator-pair MAC test, focusing on `(M)` forms plus some plain accumulator operations and a small `.data` payload at the end. It checks that mixed signed/unsigned multiplication semantics integrate correctly with `A1`/`A0`.
- Notables/risks/study notes: The visible `.data` symbols `DATA0` and `DATA1` are present but unused by the shown instruction stream, so they likely exist as nearby fixture data or legacy payload. Study this file as a mix-mode semantic regression and be aware that identical-looking arithmetic lines can differ only by the `(M)` suffix.
