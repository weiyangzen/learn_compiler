# Research: sources/gcc/gcc/rust/parse/rust-parse-impl-macro.cc

## Purpose
`rust-parse-impl-macro.cc` provides the explicit template instantiation of the generic Rust parser for `MacroInvocLexer`, the alternate token source used while parsing macro invocation token streams.

## Important APIs/Data Structures
- Includes `rust-parse-impl.hxx` and `rust-macro-invoc-lexer.h`.
- Its only definition is `template class Parser<MacroInvocLexer>;`.

## Control Flow
- There is no runtime parser logic here.
- The file exists to force build-time generation of parser code specialized for `MacroInvocLexer`.

## Dependencies
- Depends on the parser template implementation bundle in `rust-parse-impl.hxx`.
- Depends on `MacroInvocLexer` from `rust-macro-invoc-lexer.h`.

## Integration Points
- This file makes the generic parser reusable in macro-related contexts where tokens come from macro-invocation expansion/lexing rather than the normal source lexer.
- It pairs with `rust-parse-impl-macro.hxx`, which defines many of the macro-specific parsing routines that the instantiated parser will use.

## Risks
- Any parser functionality that assumes `Lexer`-specific behavior instead of the token-source abstraction can fail here during compilation or use.
- Like the regular lexer instantiation unit, this file is sensitive to incomplete template definitions and header-order issues.

## Test/Build Signals
- Successful compilation and linking of `Parser<MacroInvocLexer>` is the main signal.
- No standalone tests are embedded in the file.
