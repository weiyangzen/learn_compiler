# Research: sources/bpf-next/arch/x86/math-emu/polynom_Xsig.S

Source group: `group-000947-f72227e40573`
Grouped report: `Docs/researches/groups/group-000947-f72227e40573_research.md`

## `sources/bpf-next/arch/x86/math-emu/polynom_Xsig.S`
- Purpose: Horner-style polynomial evaluation in 12-byte fixed-point precision, adding the result into an `Xsig` accumulator.
- Important symbols: `polynomial_Xsig`, local temporaries `SUM_*`, `ACCUM_*`, `OVERFLOWED`.
- Dependencies/integration: Called from multiple `poly_*` C routines; uses the `Xsig` layout contract from `fpu_emu.h`.
- Risks/study notes: The routine partially tracks overflow between iterations via `OVERFLOWED`, but the header comment explicitly says final-result overflow is not controlled. It assumes careful caller-side range management.
