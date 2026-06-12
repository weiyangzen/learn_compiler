# Research: sources/gcc/gcc/rust/ast/rust-ast-formatting.h

## Purpose
`rust-ast-formatting.h` declares small formatting helpers shared by Rust AST stringification code. It is a lightweight utility header for indentation, delimiter formatting, attribute rendering, and quoted-string cleanup.

## Important APIs/data structures
The header defines `enum indent_mode { enter, out, stay }` and `enum AttrMode { OUTER, INNER }`. It then declares:
- `std::string indent_spaces(indent_mode mode)`
- `std::string get_string_in_delims(std::string str_input, DelimType delim_type)`
- `std::string get_mode_dump_desc(AttrMode mode)`
- `std::string append_attributes(std::vector<Attribute> attrs, AttrMode mode)`
- `std::string unquote_string(std::string input)`

## Control flow
There is no heavy logic in the header itself; it defines the small enums that drive formatting policy and forwards all behavior to the `.cc` implementation. The API shape makes the module mostly functional, with plain string inputs/outputs rather than mutable formatter objects.

## Dependencies
Direct includes are `rust-ast.h` and `rust-system.h`. The declarations depend on AST types such as `Attribute` and `DelimType`, along with the standard string/vector types exposed through the transitively included frontend headers.

## Integration points
This header is pulled into the umbrella `rust-ast-full.h`, which means all code that includes the full AST can also reach these formatting utilities. It therefore serves as a common helper layer for `as_string()` style APIs rather than for visitor-based traversal.

## Risks
The API is intentionally simple but exposes stateful behavior indirectly through `indent_spaces`, whose implementation uses hidden static state. Passing attribute vectors by value in `append_attributes` can impose unnecessary copies if used on large attribute lists. The small enum-based interface also means every new attribute-printing mode or delimiter variant requires explicit API expansion.

## Test/build signals
The header is guarded by `RUST_AST_FORMATTING_H` and has a very small, stable surface. There are no embedded assertions or tests here; correctness depends on the paired implementation and on callers using the indentation protocol consistently.
