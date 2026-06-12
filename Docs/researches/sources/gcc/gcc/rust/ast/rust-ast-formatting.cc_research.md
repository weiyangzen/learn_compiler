# Research: sources/gcc/gcc/rust/ast/rust-ast-formatting.cc

## Purpose
`rust-ast-formatting.cc` implements a small set of string-formatting helpers used by AST dumping and stringification code. It is not a full pretty-printer; it provides common textual utilities such as indentation tracking, delimiter wrapping, attribute-list formatting, and quote stripping.

## Important APIs/data structures
The file implements `indent_spaces(indent_mode)`, `get_string_in_delims(std::string, DelimType)`, `get_mode_dump_desc(AttrMode)`, `append_attributes(std::vector<Attribute>, AttrMode)`, and `unquote_string(std::string)`. The key enums come from the header: `indent_mode` with `enter`, `out`, `stay`, and `AttrMode` with `OUTER` / `INNER`.

## Control flow
`indent_spaces` uses a function-local static `indent` counter, decrementing before output on `out`, incrementing after output on `enter`, and otherwise returning the current indentation string. `get_string_in_delims` switches on `DelimType` and surrounds the payload with matching delimiters. `append_attributes` temporarily increases indentation, emits a labeled section header, then either prints `none` or appends each attribute’s `as_string()` result on separate lines. `unquote_string` asserts that the input starts and ends with double quotes, then strips them.

## Dependencies
The only direct include is `rust-ast-full.h`, which supplies `Attribute`, `DelimType`, assertion macros, and other AST support types used by these helpers.

## Integration points
These routines are utility-level glue used by AST `as_string()` and related formatting code across the Rust frontend. `append_attributes` directly relies on `Attribute::as_string()`, so it integrates with the AST node printing layer rather than the visitor-based token collector.

## Risks
The static indentation counter makes `indent_spaces` stateful and non-reentrant; nested callers, concurrent use, or mismatched `enter`/`out` pairs can desynchronize formatting. `get_string_in_delims` returns an error marker string for unknown delimiters rather than reporting diagnostics. `unquote_string` trusts callers and aborts on malformed input via `rust_assert`.

## Test/build signals
The implementation is small and easy to compile, but there are no explicit tests. The use of `rust_assert` in `unquote_string` and the centralized switch statements provide some runtime safety signals. Successful builds mainly validate that the AST types still expose the methods and enums these helpers expect.
