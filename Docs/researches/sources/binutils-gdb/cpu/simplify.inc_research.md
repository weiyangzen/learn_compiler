# Research: sources/binutils-gdb/cpu/simplify.inc

Source group: `group-000168-c278e6d0c953`
Grouped report: `Docs/researches/groups/group-000168-c278e6d0c953_research.md`

## `sources/binutils-gdb/cpu/simplify.inc`
- Purpose: Scheme-like macro convenience layer for GNU Binutils `.cpu` architecture description files.
- Important symbols/configuration: wrapper `define-pmacro` forms such as `define-normal-enum`, `define-normal-ifield`, `define-normal-hardware`, `define-normal-operand`, `define-normal-insn`, plus shorthand aliases like `dnf`, `dnh`, `dno`, `dni`, `dnmi`.
- Dependencies: assumes a surrounding macro system that already provides primitives like `define-full-enum`, `define-full-ifield`, `define-full-hardware`, `define-derived-operand`, and related `.cpu` processing infrastructure.
- Integration role: reduces verbosity and standardizes common declarations in CPU description sources, which feed assembler/disassembler/simulator generation.
- Risks: purely positional wrapper APIs make misuse easy; shorthand forms can obscure which defaults are being applied; comments note deprecated aliases still in wide use.
- Study notes: this file is best read as a DSL adapter. Track which “full” primitive each macro expands to and what defaults it injects, especially mode/default handler behavior.
