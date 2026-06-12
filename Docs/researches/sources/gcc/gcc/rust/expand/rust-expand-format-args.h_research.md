# Research: sources/gcc/gcc/rust/expand/rust-expand-format-args.h

## Purpose
Declares the formatter-lowering entry point that converts parsed format argument syntax into an AST fragment.

## Important APIs/Data Structures
- `tl::optional<AST::Fragment> expand_format_args(AST::FormatArgs&, std::vector<std::unique_ptr<AST::Token>>&&)`.
- Uses `AST::FormatArgs` as input and returns an `AST::Fragment`, matching the macro-expansion pipeline’s transport type.

## Control Flow
The interface is single-stage: given a parsed `FormatArgs` node plus its token stream, return a fully expanded fragment or `nullopt` on failure.

## Dependencies
- `optional.h`.
- `rust-ast-fragment.h`.

## Integration Points
- Consumed by `rust-macro-builtins-format-args.cc`.
- Lives in the `Rust::Fmt` namespace, separating parser-side macro handling from formatter AST construction.

## Risks
- The narrow interface hides substantial assumptions about the shape of `AST::FormatArgs`; callers must ensure parsing has already normalized the input correctly.

## Test/Build Signals
No tests here. Success is signaled by the presence of a non-empty returned fragment usable by the macro expansion visitor.
