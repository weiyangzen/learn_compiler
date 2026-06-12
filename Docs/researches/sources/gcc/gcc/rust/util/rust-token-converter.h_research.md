# Research: sources/gcc/gcc/rust/util/rust-token-converter.h

## Purpose
This header declares the conversion interface between gccrs tokens and proc-macro token streams.

## Important APIs/data structures
- `ProcMacro::TokenStream convert(const std::vector<const_TokenPtr> &tokens);`
- `std::vector<const_TokenPtr> convert(const ProcMacro::TokenStream &ts);`
- `ProcMacro::Literal convert_literal(const_TokenPtr lit);`

## Control flow
- The header only defines the conversion surface; the implementation in `rust-token-converter.cc` handles the actual token-kind dispatch and recursion.

## Dependencies
- Includes `rust-system.h`, `rust-token.h`, and `libproc_macro_internal/proc_macro.h`.

## Integration points
- Used by procedural macro invocation and expansion code whenever tokens must cross the boundary between gccrs’s lexer and the proc-macro ABI layer.

## Risks
- The two functions share the same name `convert` for opposite directions, which is convenient but can be ambiguous in error messages or when reading call sites without types nearby.

## Test/build signals
- No tests are present in the header.
- Signature mismatches would surface immediately against `rust-token-converter.cc`.
