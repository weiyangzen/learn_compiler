# Research: sources/binutils-gdb/gold/expression.cc

Source group: `group-000432-50e17de3a70a`
Grouped report: `Docs/researches/groups/group-000432-50e17de3a70a_research.md`

## `sources/binutils-gdb/gold/expression.cc`
Purpose: implementation of linker-script expression parsing/evaluation for gold, including symbol references, dot (`.`), operators, and built-in linker-script functions.

Important symbols/configuration:
- `Expression::Expression_eval_info` carries all evaluation context: `symtab`, `layout`, dot state, result section/alignment/type/visibility sinks, and a validity flag for not-yet-finalized values.
- Core expression node families: `Integer_expression`, `Symbol_expression`, `Dot_expression`, `Unary_expression`, `Binary_expression`, `Trinary_expression`.
- Built-ins implemented here include `ABSOLUTE`, `ALIGN`, `ASSERT`, `ADDR`, `ALIGNOF`, `CONSTANT`, `DEFINED`, `LOADADDR`, `SIZEOF`, `SIZEOF_HEADERS`, `SEGMENT_START`, `MAX`, `MIN`.
- C-facing constructors `script_exp_*` are the parser interface.

Dependencies:
- `parameters.h`, `symtab.h`, `layout.h`, `output.h`, `script.h`, `script-c.h`, `elfcpp.h`.

Integration role:
- Sits between linker-script parsing and final layout/symbol assignment, with explicit support for section-relative values and deferred validity.

Risks:
- `DATA_SEGMENT_ALIGN`, `DATA_SEGMENT_RELRO_END`, and `DATA_SEGMENT_END` are explicitly incomplete/stubbed.
- Binary/logical operator macros evaluate both operands eagerly; linker-script `&&`/`||` do not short-circuit here.
- Section-relative arithmetic in relocatable links can produce warnings or section-loss depending on operator shape.
- Dot handling is intentionally restricted; assigning dot from non-absolute non-section-safe expressions is sensitive.

Study notes:
- The most important concept is that evaluation returns both a numeric value and optional section/alignment metadata.
- Read `eval_maybe_dot` first, then `Symbol_expression`, `Dot_expression`, the operator macros, and finally the built-in function classes.
