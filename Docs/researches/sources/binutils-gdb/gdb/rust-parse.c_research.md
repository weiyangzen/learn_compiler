# Research: sources/binutils-gdb/gdb/rust-parse.c

Source group: `group-000351-2d743f49322b`
Grouped report: `Docs/researches/groups/group-000351-2d743f49322b_research.md`

## `sources/binutils-gdb/gdb/rust-parse.c`
- Purpose: Rust expression parser and lexer for GDB, including self-tests for lexing.
- Important symbols/configuration:
  - `number_regex_text` / `number_regex`: regex-driven numeric lexer supporting Rust integer bases, separators, float forms, and suffixes.
  - Token model: `enum token_type`, `identifier_tokens`, `operator_tokens`.
  - `rust_parser`: stateful parser around `parser_state`, with lexing helpers, Pratt/precedence binary parser (`parse_binop`), type parser, path parser, and atom/suffix parsing.
  - Key parse routines: `parse_array`, `parse_struct_expr`, `parse_range`, `parse_addr`, `parse_field`, `parse_index`, `parse_call`, `parse_type`, `parse_path`, `parse_string`, `parse_tuple_struct`, `parse_path_expr`.
  - Completion support: `COMPLETE` token plus `completion_op`.
  - `INIT_GDB_FILE (rust_exp)`: compiles number regex and registers lexer self-tests.
- Dependencies/integration:
  - Produces operation trees from `rust-exp.h` and generic expression ops.
  - Uses `rust_lang` helpers for name resolution and type lookup.
  - Integrates with GDB completion and parser-state infrastructure (`mark_struct_expression`, `push_dollar`, `block_tracker`).
- Risks:
  - Parser coverage is intentionally partial: tuple expressions are explicitly unsupported.
  - Path/type parsing contains Rust-vs-GDB extensions and approximations, e.g. `extern` to bypass current crate prefixing.
  - Number handling includes nontrivial corner cases (`23.` vs `23.g()`), implemented through regex plus post-fixup.
  - String/char lexing is strict and will throw on malformed escapes; behavior depends on charset conversion helpers.
- Study notes:
  - `parse_path` is the key Rust namespace adapter: it rewrites `self::`, `super::`, leading `::`, and generic arguments into lookup names GDB can resolve.
  - Self-tests are valuable because much of the complexity lives in lexing, not grammar reduction.
