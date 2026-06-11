# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-scalar-doubling-mul.s

Source group: `group-000212-04154dd0147c`
Grouped report: `Docs/researches/groups/group-000212-04154dd0147c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-scalar-doubling-mul.s`
- Purpose: positive test for scalar saturating doubling multiply families and scalar-by-element indexed forms.
- Important symbols/configuration: covers register-register and vector-element forms for `sqdmlal`, `sqdmlsl`, `sqdmull`, `sqdmulh`, `sqrdmulh` over `h`/`s`/`d` destinations and legal element indices.
- Dependencies: scalar AdvSIMD parser and lane-index validation.
- Integration role: complements vector multiply-element coverage with scalar encodings.
- Risks: no explicit illegal forms, so boundary rejection is left elsewhere.
- Study notes: the split between plain scalar operands and `vN.h[idx]` / `vN.s[idx]` forms is the main thing being exercised.
