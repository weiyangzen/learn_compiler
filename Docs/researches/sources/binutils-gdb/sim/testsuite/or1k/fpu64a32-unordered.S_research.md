# Research: sources/binutils-gdb/sim/testsuite/or1k/fpu64a32-unordered.S

Source group: `group-000665-47126fe1148d`
Grouped report: `Docs/researches/groups/group-000665-47126fe1148d_research.md`

## `sources/binutils-gdb/sim/testsuite/or1k/fpu64a32-unordered.S`
- Purpose/config: OR1K double-precision unordered compare test for the 64-bit-FPU-on-32-bit-register ABI style, with doubles split across register pairs. It validates NaN-driven unordered flag behavior.
- Key symbols/deps/integration/risks: uses paired-register forms like `lf.sub.d r16,r18, ...` and reports both halves of loaded doubles/NaN. Integration role is paired-register FPU compare semantics; risk is dependence on exact register-pair conventions and helper visibility rather than broad arithmetic coverage.
