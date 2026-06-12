# Research: sources/gcc/gcc/rust/expand/rust-macro-builtins-format-args.cc

## Purpose
Parses builtin `format_args!` and `format_args_nl!` invocations into an `AST::FormatArgs`, then immediately lowers them into a normal expression fragment.

## Important APIs/Data Structures
- `FormatArgsInput` and `FormatArgsParseError`: local parsing structs; only `MissingArguments` is modeled.
- `format_args_parse_expr(...)`: parses the leading format expression and supports eager macro re-expansion when that expression is itself a macro.
- `format_args_parse_arguments(...)`: parses positional and named format arguments into `AST::FormatArguments`.
- `MacroBuiltin::format_args_handler(...)`: builtin transcriber entry point.

## Control Flow
The handler lexes the invocation token tree, determines the closing delimiter with `macro_end_token`, parses the leading format expression, and bails out early with an eager builtin re-invocation fragment if that expression is another macro. It then parses trailing arguments, optionally appends a newline for `format_args_nl!`, feeds the string into `Fmt::Pieces::collect`, constructs an `AST::FormatArgs`, and calls `Fmt::expand_format_args` to emit the final fragment.

## Dependencies
- `rust-ast-fragment.h`, `rust-fmt.h`, `rust-macro-builtins-helpers.h`, `rust-expand-format-args.h`.
- Uses `MacroInvocLexer`, `Parser<MacroInvocLexer>`, and AST formatting argument types.

## Integration Points
- Registered in `rust-macro-builtins.cc` through `format_args_maker`.
- Passes parsed format pieces into `rust-expand-format-args.cc` for final AST construction.

## Risks
- Parsing is incomplete: comments call out missing EOF handling, implicit-capture policy, raw-string behavior, and graceful parser error handling.
- The code currently `rust_assert`s that the format expression is a literal if it is not a macro invocation.
- Named and positional argument ordering validation is not enforced here beyond syntactic parsing.

## Test/Build Signals
- Returns eager builtin fragments when the first argument is a macro invocation, which is a concrete observable behavior.
- Emits `rust_error_at` if argument parsing fails and returns `tl::nullopt`.
- Downstream failures from `Fmt::expand_format_args` become `AST::Fragment::create_error()`.
