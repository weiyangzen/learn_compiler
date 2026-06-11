# Research: sources/binutils-gdb/gas/expr.c

Source group: `group-000209-4a0ea0469bdb`
Grouped report: `Docs/researches/groups/group-000209-4a0ea0469bdb_research.md`

## `sources/binutils-gdb/gas/expr.c`
- Purpose: GAS’s general expression parser/evaluator. It tokenizes literals and symbols, parses unary/binary operators with configurable precedence, builds deferred symbolic expressions, and partially resolves them when possible.
- Important symbols/configuration: `make_expr_symbol` wraps nontrivial expressions in synthetic symbols in `expr_section`; `expr_symbol_where` preserves source locations for those synthetic symbols. `generic_bignum` and `generic_floating_point_number` are shared scratch storage for large integers and floats. `operand`, `expr`, and `resolve_expression` are the core pipeline. `literal_prefix_dollar_hex`, `expr_set_precedence`, and many `md_*` hooks make behavior target- and mode-dependent.
- Dependencies: deeply tied to GAS core lexer/parser globals (`input_line_pointer`, sections, fragments, symbols) plus target hooks such as `md_operator`, `md_operand`, `md_parse_name`, `md_optimize_expr`, and local-label helpers. It uses `safe-ctype.h` and symbol-resolution helpers heavily.
- Integration role: foundational parser used by directives, fixup creation, reloc expressions, current-location handling, and synthetic helper symbols like `.startof.` / `.sizeof.`.
- Risks: lots of mutable global/shared state. `generic_bignum`/float buffers are overwritten by subsequent parses. Parsing behavior changes under MRI mode, local-label modes, and target hooks. `get_symbol_name` mutates the input buffer in place. Deferred vs eager evaluation (`expr_mode`) materially changes symbol cloning and reduction.
- Study notes: trace `operand` first to understand literal/name handling, then `expr` for precedence and algebraic simplifications, then `resolve_expression` for post-parse folding rules. The enum/operator contract must match `expr.h`.
