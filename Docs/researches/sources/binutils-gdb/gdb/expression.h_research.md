# Research: sources/binutils-gdb/gdb/expression.h

Source group: `group-000301-41c3d2f33a20`
Grouped report: `Docs/researches/groups/group-000301-41c3d2f33a20_research.md`

## `sources/binutils-gdb/gdb/expression.h`
Purpose: main expression AST interface and parser/evaluator API. It defines opcodes, evaluation modes, the `expr::operation` base class, the `expression` object wrapper, innermost-block tracking, parser flags, and completion hooks.

Important symbols/configuration: `enum exp_opcode` via `std-operator.def`, `enum noside`, `expr::operation`, `expression` with `language_defn`, `gdbarch`, and `op`, `innermost_block_tracker`, `parser_flag`, and parser entry points like `parse_expression`, `parse_expression_for_completion`, and `parse_exp_1`. `evaluate_subexp_do_call` is the shared function-call evaluator used by operation objects.

Dependencies/integration: this is the hub between parsers, AST operations from `expop.h`, evaluation logic in other translation units, and completion machinery. It also exposes `expression::uses_objfile`, which matters for invalidation when objfiles unload.

Risks: the `noside` contract explicitly admits it still reads target memory in many cases, so users of `EVAL_AVOID_SIDE_EFFECTS` must not assume a pure type-only pass. `exp_opcode` is `uint8_t`, so opcode growth is intentionally bounded.

Study notes: learn the separation of concerns: parsers build `expression.op`, operation subclasses implement semantics, and `expression` mainly carries language/architecture context. `innermost_block_tracker` is important for name resolution and completion context.
