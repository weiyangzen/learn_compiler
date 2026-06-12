# Research: sources/gcc/gcc/rust/parse/rust-parse-impl-lexer.cc

## Purpose
`rust-parse-impl-lexer.cc` provides the explicit template instantiation of the generic Rust parser for the normal token source type `Lexer`.

## Important APIs/Data Structures
- The file includes `rust-parse-impl.hxx`.
- Its only definition is `template class Parser<Lexer>;`.

## Control Flow
- There is no runtime control flow in this file.
- The effective role is build-time: force generation of `Parser<Lexer>` code from the templated parser implementation set.

## Dependencies
- Includes `rust-parse-impl.hxx`, which in turn aggregates the templated parser implementation headers.
- Depends on the `Lexer` type and the full `Parser` template definition being visible through the included header.

## Integration Points
- This translation unit is the normal parser instantiation point for parsing token streams produced by the standard Rust lexer.
- It complements `rust-parse-impl-macro.cc`, which instantiates the same parser template for macro-invocation token sources.

## Risks
- If any parser template member is declared but not defined in the included implementation set, this file is where link/build failures will surface for ordinary parsing.
- Template-instantiation files are easy to overlook during parser refactors; missing includes or signature drift can break large parts of the frontend with minimal local code.

## Test/Build Signals
- The strongest signal here is build success: explicit instantiation must compile and link cleanly.
- No file-local tests exist.
