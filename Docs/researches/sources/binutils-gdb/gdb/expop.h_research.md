# Research: sources/binutils-gdb/gdb/expop.h

Source group: `group-000301-41c3d2f33a20`
Grouped report: `Docs/researches/groups/group-000301-41c3d2f33a20_research.md`

## `sources/binutils-gdb/gdb/expop.h`
Purpose: core expression-operation model for GDB’s parsed AST. It defines dozens of concrete `expr::operation` subclasses, generic tuple-based helpers, objfile-reference tracking, constant-folding predicates, dumping hooks, and agent-expression generation entry points.

Important symbols/configuration: `expr::operation` base class and helpers `tuple_holding_operation` and `maybe_constant_operation`; `check_objfile` overload set; `check_constant` overload set; `convert_reference_to_target_type`; and many concrete operations like `var_value_operation`, `add_operation`, `structop_*`, `assign_operation`, `funcall_operation`, `type_operation`, `decltype_operation`, and `cxx_cast_operation`. Many operations override `do_generate_ax` to lower into agent expressions via `gen_expr_binop`/`gen_expr_unop`/`gen_expr_structop`.

Dependencies/integration: tightly coupled to `expression.h`, type/value APIs, symbol/block/minsym representations, C/C++ ABI helpers, and agent-expression support. `expprint.c` supplies several `dump_for_expression` overload implementations used here.

Risks: this header embeds substantial behavior inline, so ABI/compile-cost sensitivity is high. Correctness depends on subtle evaluation-mode distinctions (`EVAL_NORMAL` vs `EVAL_AVOID_SIDE_EFFECTS`), lvalue/reference handling, and opcode-specific coercions. The many templated operation families make debugging dispatch errors harder.

Study notes: study in layers. First learn the generic scaffolding (`operation`, tuple storage, constant/objfile checks). Then examine representative concrete ops: variable lookup, arithmetic, dereference/address-of, struct/member access, casts, and function call. The repeated pattern is “evaluate operands, normalize reference/lvalue concerns, then delegate to `eval_op_*` helpers.”
