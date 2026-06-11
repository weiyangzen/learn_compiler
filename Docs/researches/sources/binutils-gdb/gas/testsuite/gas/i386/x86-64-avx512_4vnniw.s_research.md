# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512_4vnniw.s

Source group: `group-000241-b53fe887e509`
Grouped report: `Docs/researches/groups/group-000241-b53fe887e509_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512_4vnniw.s`
- Purpose: positive coverage for AVX512_4VNNIW dot-product instructions in 64-bit mode.
- Important symbols/config: `_start:` then `.intel_syntax noprefix`; only `vp4dpwssd` and `vp4dpwssds`, with masks, zeroing, large indexed addressing, and Disp8 boundary offsets.
- Dependencies: depends on EVEX parsing, mask handling, memory-source forms, and correct compressed displacement scaling for the instruction’s XMM memory operand.
- Integration role: narrow extension-specific assembler test, parallel in structure to the 4FMAPS file.
- Risks: no invalid-group or illegal-width cases here; semantic rejection coverage must live in separate files not shown.
- Study notes: the instruction family is tiny; this file is mainly about operand legality and encoding boundaries rather than breadth.
