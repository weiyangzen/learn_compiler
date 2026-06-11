# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-evex-lig.s

Source group: `group-000248-f0bb10fe5b0e`
Grouped report: `Docs/researches/groups/group-000248-f0bb10fe5b0e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-evex-lig.s`
Purpose: assembler-input stress test for EVEX-encoded scalar x86-64 instructions whose `L` field is ignored. It exercises a very broad matrix of accepted spellings and operand forms rather than implementing runtime logic.

Important symbols/configuration: `.text`, `_start`, then a long AT&T block followed by `.intel_syntax noprefix`. Coverage includes scalar FP arithmetic, compares, conversions, FMA/FMSUB variants, reciprocal/sqrt helpers, moves, fixup/round/mantissa/exponent ops, and unsigned-conversion forms. EVEX features under test are mask registers (`{%k7}` / `k5{k7}`), zeroing `{z}`, SAE and rounding controls (`{sae}`, `{rn-sae}`, `{ru-sae}`, `{rd-sae}`, `{rz-sae}`), immediate predicates, and memory displacements chosen around compressed-disp8 boundaries like `1016/1024/-1024/-1032` and `508/512/-512/-516`.

Dependencies: relies on GAS x86 parser/encoder support for EVEX, both AT&T and Intel syntaxes, scalar AVX-512/AVX512ER-style mnemonics, high XMM/K registers, and relocation-free effective addresses.

Integration role: this is a positive-acceptance corpus for the `gas/i386` testsuite. The file’s value is in breadth: it checks that the assembler accepts the full Cartesian product of syntax variants that should map to EVEX LIG encodings.

Risks: the file is source-only and does not show expected bytes here, so actual encoding validation depends on companion tests not included in the prompt. Its size makes omissions or duplicated coverage hard to spot manually. It is also almost entirely positive coverage; rejection behavior for illegal combinations is not visible.

Study notes: use this as a reference for EVEX scalar syntax shape. The disp8 boundary choices are especially useful for understanding compressed displacement scaling, and the dual-syntax halves show the operand-order differences very clearly.
