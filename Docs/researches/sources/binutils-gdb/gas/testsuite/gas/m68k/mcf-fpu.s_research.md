# Research: sources/binutils-gdb/gas/testsuite/gas/m68k/mcf-fpu.s

Source group: `group-000254-aea664fd4643`
Grouped report: `Docs/researches/groups/group-000254-aea664fd4643_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/m68k/mcf-fpu.s`
- Purpose: large ColdFire FPU opcode matrix covering unary ops, binary ops, move ops, conversions, comparisons, and FP register-list moves.
- Important symbols/configuration: no labels beyond `.text`; mnemonic families include plain, single-precision-style, and double-precision-style prefixed variants such as `fsqrt*`, `fssqrt*`, `fdsqrt*`, then similarly for `fabs`, `fneg`, `fdiv`, `fadd`, `fmul`, `fsub`, `fmove`, `fint`, `fintrz`, and `fcmp`.
- Key instructions/configuration: source operands span `%fp0`, `%d5`, `%a4@`, `%a3@+`, `%a2@-`, `%fp@(8)`, and `%pc@(.+0x1238)`; size suffixes include `b`, `w`, `l`, `s`, and `d`; the tail covers `fmovemd`/`fmovem` with both register lists (`%fp0-%fp3/%fp6`) and raw masks (`#0x27`, `#0xe1`).
- Dependencies: requires the ColdFire FPU backend, FPU register-list parser, PC-relative displacement parsing, and correct distinction between register-register and memory-to-FP forms.
- Integration role: broad assembler regression coverage for ColdFire FPU mnemonic tables and operand grammar, especially suffix-driven opcode selection.
- Risks/study notes: this is mainly a positive acceptance matrix; the most subtle areas are suffix overloads, PC-relative memory syntax, and the dual `fmovem` representations (explicit FP register lists versus numeric masks).
