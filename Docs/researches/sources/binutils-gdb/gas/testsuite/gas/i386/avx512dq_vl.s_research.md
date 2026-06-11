# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512dq_vl.s

Source group: `group-000234-5614dc4f73e0`
Grouped report: `Docs/researches/groups/group-000234-5614dc4f73e0_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512dq_vl.s`
Purpose: large positive-coverage assembler input for 32-bit AVX512DQ+VL encodings. It exercises a broad slice of EVEX forms for XMM/YMM-width instructions, then repeats the same space in Intel syntax.

Important symbols/configuration: `.text`, `_start`, and a mid-file `.intel_syntax noprefix` switch. The file stresses masked destinations `{%k7}`/`{k7}`, zero-masking `{z}`, broadcast memory forms `{1to2}/{1to4}/{1to8}`, immediate fields (`$0xab`, `$123`), and disp8 boundary values such as `2032/2048`, `4064/4096`, `508/512`, and matching negative offsets. It also uses GAS-specific mnemonic variants like `...x`/`...y` on some AT&T forms to pin operand-width interpretation.

Dependencies: depends on GAS i386 EVEX parsing/encoding, register-mask parsing, broadcast syntax, memory addressing, and dual AT&T/Intel syntax support. The opcode set spans conversions, broadcasts, extracts/inserts, classification, logical ops, range/reduce ops, truncating converts, and mask-vector moves.

Integration role: this is a parser/encoder regression corpus. Its value is breadth: one source file covers many AVX512DQ/VL instruction families and operand-mode combinations without needing runtime execution.

Risks: it is purely a positive assembly corpus; no visible negative cases or expected disassembly sidecar is shown here. The file is also high-maintenance because mnemonic aliases, boundary displacements, and EVEX feature interactions are easy to regress when parser tables change.

Study notes: read it as a matrix, not as algorithms. The recurring pattern is register form, masked form, masked-zero form, memory form, large displacement, compressed-disp boundary, broadcast form, then Intel-syntax mirror. The disp8 values are especially important because they verify compressed displacement scaling per element width.
