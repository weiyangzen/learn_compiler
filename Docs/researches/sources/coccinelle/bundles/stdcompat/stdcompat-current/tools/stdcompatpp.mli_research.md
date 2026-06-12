# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/tools/stdcompatpp.mli

## Purpose
This interface defines the lexer abstraction used by the `stdcompatpp` preprocessing tool. It hides the concrete option and lexer-state representations while publishing two lexer entrypoints, one for OCaml input and one for C input.

## Important APIs/Data Structures
- Abstract types:
  - `type options`
  - `type lexer_state`
- `type lexer = options -> lexer_state -> Lexing.lexbuf -> unit`
  This encodes a stateful lexing function that mutates or advances a lexing buffer in-place.
- Exposed lexer implementations:
  - `ocaml_lexer`
  - `c_lexer`

## Control Flow
1. A caller obtains or constructs opaque `options` and `lexer_state` values through the implementation side.
2. The caller selects either `ocaml_lexer` or `c_lexer` depending on source language.
3. The selected lexer consumes a `Lexing.lexbuf` and performs side-effecting lexing work.

## Dependencies
- Depends on OCaml `Lexing.lexbuf`.
- The actual implementation likely depends on generated lexers or parser support, but those details are intentionally hidden by the abstract interface.

## Integration Points
- The abstract `lexer` signature is a reusable hook for any code that wants to preprocess or tokenize stdcompat-related sources without knowing internal lexer-state structure.
- Publishing both OCaml and C lexers indicates the tool bridges multi-language preprocessing in one module family.

## Risks
- Because `options` and `lexer_state` are abstract, external callers cannot construct or inspect them without companion implementation functions; that keeps invariants strong but makes discoverability weak from this file alone.
- The `unit` return type means success, failure, and produced artifacts must be communicated through mutable state, side effects, or exceptions, which can complicate debugging.

## Test/Build Signals
- Build-time signal is that lexer implementations must conform exactly to the shared `lexer` type.
- Runtime signal is language-specific lexing success on OCaml and C inputs; this interface suggests separate tests should exist for both lexer entrypoints.
