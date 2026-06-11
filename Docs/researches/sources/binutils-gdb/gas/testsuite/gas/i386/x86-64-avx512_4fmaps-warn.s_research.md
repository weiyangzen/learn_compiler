# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512_4fmaps-warn.s

Source group: `group-000241-b53fe887e509`
Grouped report: `Docs/researches/groups/group-000241-b53fe887e509_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512_4fmaps-warn.s`
- Purpose: warning-path coverage for AVX512_4FMAPS register-group rules.
- Important symbols/config: no `_start:` needed; only `v4fmaddps` and `v4fnmaddps` with `%zmm0` through `%zmm4` as the grouped source register and `%zmm10` as destination.
- Dependencies: depends on GAS semantic validation beyond syntax, specifically the special contiguous register-group requirement for 4FMAPS instructions.
- Integration role: negative companion to the positive `x86-64-avx512_4fmaps.s`; it likely expects warnings rather than hard errors from the testsuite driver.
- Risks: without the expected stderr file, the precise warning condition is inferred only from the comment; coverage is limited to one destination register and one memory operand shape.
- Study notes: this file shows that some EVEX instructions impose register-group semantics that the assembler checks independently of opcode spelling.
