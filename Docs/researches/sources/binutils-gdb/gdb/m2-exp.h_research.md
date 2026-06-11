# Research: sources/binutils-gdb/gdb/m2-exp.h

Source group: `group-000326-bf1b8710a73c`
Grouped report: `Docs/researches/groups/group-000326-bf1b8710a73c_research.md`

## `sources/binutils-gdb/gdb/m2-exp.h`

- Purpose: Modula-2 expression-operation node definitions for the newer expression engine.
- Important symbols:
  - External evaluators `eval_op_m2_high` and `eval_op_m2_subscript`.
  - `expr::m2_unop_high_operation` for Modula-2 `HIGH`.
  - `expr::m2_binop_subscript_operation` for Modula-2 subscripting.
- Dependencies: built on `expop.h` tuple-based operation framework and the evaluator functions implemented in `m2-lang.c`.
- Integration role: parser-produced AST nodes call back into Modula-2-specific semantic helpers while still fitting the generic expression opcode system (`UNOP_HIGH`, `BINOP_SUBSCRIPT`).
- Risks: semantics are split between inline node evaluation and out-of-line helpers; changes to coercion or unbounded-array rules must stay aligned with `m2-lang.c`.
- Study notes: this file is thin but shows where Modula-2 diverges from generic expression behavior: `HIGH` and subscript semantics are language-defined, not reused from C.
