# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx2-wig.s

Source group: `group-000241-b53fe887e509`
Grouped report: `Docs/researches/groups/group-000241-b53fe887e509_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx2-wig.s`
- Purpose: positive assembler coverage for AVX2 integer instructions whose encoding uses WIG semantics; it checks that GAS accepts the full instruction family in 64-bit mode.
- Important symbols/config: only `.text` and `_start:`; all operands are register/memory/immediate forms in AT&T syntax, centered on `%ymm4/%ymm6/%ymm2` and `%rcx`.
- Dependencies: relies on x86-64 AVX2 instruction parsing/encoding, especially WIG handling for ops like `vmovntdqa`, `vpabs*`, `vpmovsx*`, `vpmovzx*`, `vpsll*`, `vpsrl*`, `vpalignr`, `vpblendw`.
- Integration role: acts as a dense opcode acceptance corpus inside `gas/testsuite/gas/i386`, likely paired with expected disassembly/object output elsewhere in the testsuite.
- Risks: no Intel-syntax mirror here; no negative cases; no explicit expected bytes in-file, so regressions in exact encoding vs mere acceptance must be caught by companion test harness files not shown.
- Study notes: this file is useful as an inventory of AVX2 256-bit integer ops that gained VEX-encoded YMM forms and immediate-shift/shuffle variants.
