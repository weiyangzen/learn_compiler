# Research: sources/gcc/gcc/gengtype-parse.cc

## Purpose
`gengtype-parse.cc` is a hand-written recursive-descent parser for the restricted declaration language that `gengtype` cares about. It extracts GTY-annotated types, typedefs, and GC roots from source files and records them in gengtype's internal type model.

## Important APIs/Data Structures
- One-token lookahead:
  - `struct token { const char *value; int code; bool valid; }`
  - `token()`, `advance()`
- Diagnostics:
  - `parse_error`
  - `print_token`, `print_cur_token`
  - `require`, `require_without_advance`, `require2`, `require4`
- Parsing helpers:
  - `string_seq`
  - `require_template_declaration`
  - `consume_balanced`
  - `consume_until_eos`
  - `consume_until_comma_or_eos`
- GTY option handling:
  - `gtymarker`, `option_seq`, `option`
  - `str_optvalue_opt`, `type_optvalue`, `nestedptr_optvalue`
- Type/declarator parsing:
  - `type`
  - `declarator`, `inner_declarator`, `direct_declarator`
  - `array_and_function_declarators_opt`
  - `struct_field_seq`
- Top-level entry points:
  - `typedef_decl`
  - `struct_or_union`
  - `extern_or_static`
  - `parse_file`

## Control Flow
`parse_file` is the sole public entry point. It opens the lexer on a file with `yybegin`, then repeatedly dispatches based on the current top-level token: `extern`/`static` declarations go to `extern_or_static`, struct/union/class beginnings go to `struct_or_union`, and `typedef` goes to `typedef_decl`. After each top-level construct it sets `lexer_toplevel_done` so the lexer returns to coarse top-level scanning mode.

Within that flow, `type` parses declaration specifiers and GTY-annotated struct/union definitions. It can build scalar types, resolve typedefs, create new GTY-marked structures, skip uninteresting unmarked bodies, and reject unsupported nested typedef/enum constructs. Declarator parsing handles pointer stars, arrays, simplified function declarators, constructors/destructors, and GTY markers attached before or after identifiers. `extern_or_static` recognizes only declarations that actually carry GTY markup and records them via `note_variable`; plain declarations are ignored.

## Dependencies
- Build headers: `config.h` or `bconfig.h` depending on `HOST_GENERATOR_FILE`, plus `system.h` and `gengtype.h`.
- External lexer entry points and shared state from `gengtype-lex.l`: `yylex`, `yybegin`, `yyend`, `lexer_line`, `lexer_toplevel_done`.
- Internal model-building APIs declared in `gengtype.h`: `create_scalar_type`, `resolve_typedef`, `new_structure`, `find_structure`, `create_user_defined_type`, `create_pointer`, `create_array`, `create_field_at`, `do_typedef`, `note_variable`, `adjust_field_type`, option constructors, and `hit_error`.

## Integration Points
- Forms the parsing half of gengtype's source scanner, paired tightly with `gengtype-lex.l`.
- Populates global gengtype state consumed later by code generation and by `gengtype-state.cc` serialization.
- GTY option semantics such as `ptr_alias`, `nested_ptr`, and `user` are turned into internal `options_p` nodes here.

## Risks
- The parser is intentionally partial. It skips or approximates many C/C++ constructs and depends on GCC source patterns staying within that supported subset.
- Template support is deliberately shallow: simple `ID<...>` declarations with only limited nesting/indirection are accepted.
- Error recovery is coarse; after some parse errors the file may be only partially analyzed.
- GTY placement rules are strict, for example rejecting `GTY` after a struct identifier when a body follows.

## Test/Build Signals
- Main signal is successful `parse_file` runs across GCC source files containing GTY annotations without setting `hit_error`.
- Diagnostics are precise about file/line and expected token classes.
- Behavioral tests should include tricky cases called out in the source: template typedef names, user GTY structs, nested pointer options, constructors, and ignored access-control keywords.
