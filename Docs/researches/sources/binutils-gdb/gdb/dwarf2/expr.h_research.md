# Research: sources/binutils-gdb/gdb/dwarf2/expr.h

Source group: `group-000297-b183c41e273d`
Grouped report: `Docs/researches/groups/group-000297-b183c41e273d_research.md`

## `sources/binutils-gdb/gdb/dwarf2/expr.h`
Purpose: declares DWARF expression runtime data structures and evaluator API. Important symbols: `dwarf_value_location`, `dwarf_expr_piece`, `dwarf_stack_value`, class-like `dwarf_expr_context`, helper functions for stack/value extraction and block-shape detection, plus inline LEB128 wrappers. Dependencies: call-site definitions, DWARF core headers, value/frame/types through forward use. Integration role: public interface for evaluating location expressions and for consumers that need to pattern-match simple DWARF blocks (`fbreg`, `bregSP`, register-only forms). Risks: many methods depend on internal sequencing (`evaluate` sets context then `eval` then `fetch_result`); callers must pass correct `as_lval`/type/subobject info or synthetic-pointer handling can misrepresent data. Study notes: comments clearly document the intentional pop semantics for `DW_OP_piece`, which is one of the important non-obvious design decisions.
