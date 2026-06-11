# Research: sources/binutils-gdb/gdb/parser-defs.h

Source group: `group-000336-7c812df3252a`
Grouped report: `Docs/researches/groups/group-000336-7c812df3252a_research.md`

## `sources/binutils-gdb/gdb/parser-defs.h`
Purpose: Shared parser-side definitions used by generated/manual expression parsers: builder/state objects, completion helpers, token structs, and parsing utility declarations.

Important symbols/configuration:
- `expr_builder`: owns in-progress `expression_up`, exposes `set_operation`, `release`, `gdbarch`, `language`.
- `expr_complete_structop` and `expr_complete_tag`: completion-state objects used during parse-time TAB completion.
- `parser_state : public expr_builder`: central mutable parser context carrying input pointers, context block/pc, arglist nesting, operation stack, completion state, flags, and helpers like `push`, `push_new`, `pop`, `wrap`, `parse_error`.
- Token/container structs: `stoken`, `typed_stoken`, `stoken_vector`, `ttype`, `symtoken`, `objc_class_str`.
- Declares parser utilities: `find_template_name_end`, `copy_name`, `parse_float`, `fits_in_type`, `parser_fprintf`, `parser_debug`.

Dependencies:
- Expression subsystem (`expression.h`, `expop.h`), symbol/block types, language and internal variable concepts, completion framework.

Integration role:
- Defines the interface that yacc/bison parsers and shared parser code use to emit expression operations without manually constructing final expression trees upfront.
- Encodes parser-global behaviors like comma termination, void context, and debug/completion modes.

Risks:
- `parser_state` uses a manual operation stack and raw parser pointers (`lexptr`, `prev_lexptr`); parser actions must maintain invariants carefully.
- `mark_completion`/`mark_struct_expression` assert that only one completion state is installed.
- `push_new` stores operations directly in `std::vector`; action ordering is the parse tree construction mechanism.

Study notes:
- This file is the best map of parser architecture: parse actions push ops, later grammar reductions `wrap`/`wrap2`, and the final parser installs a root op.
- `arglist_len` plus `m_funcall_chain` is how nested call arity is tracked without recursive parser objects.
