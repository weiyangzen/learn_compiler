# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/codePieces.ml

## Purpose
This module centralizes naming conventions and common code-generation fragments shared by the code and table backends.

## Important APIs/Data Structures
- It defines canonical variable names such as `env`, `semv`, `stack`, `state`, `token`, `beforeendp`, `startp`, and `endp`.
- Semantic-value type helpers: `semvtypent`, `semvtypetok`, `semvtype`, `symvalt`, `symval`, `tokval`.
- Token pattern helpers: `tokpat`, `tokpatv`, `tokspat`, and `destructuretokendef`.
- Error/basic-module helpers: `parse_error`, `errorval`, `basics`, and `mbasics`.

## Control Flow
The file mostly computes names and IL fragments from grammar symbols. `semvtypent` and `semvtypetok` convert grammar typing information into IL types. `destructuretokendef` generates a token case-analysis function over all non-pseudo terminals. `mbasics` emits the internal `MenhirBasics` module, includes it, and installs a preallocated global parse-error exception value.

## Dependencies
It depends on `IL`, `CodeBits`, `Grammar`, `Infer`, `TokenType`, `Interface`, and `UnparameterizedSyntax`.

## Integration Points
`codeBackend` consumes nearly every definition here. `mbasics` is emitted in both code and table backends so generated parsers share token and exception scaffolding.

## Risks
These naming conventions are cross-module contracts; for example `_eRR`, `_startpos`, and `_endpos` must match lexer and keyword-rewriting behavior. Changing them in one place would break generated semantic actions or runtime error handling.

## Test/Build Signals
Tests should verify that typed and untyped tokens produce the right patterns and semantic-value types, `%token` definitions map to stable constructor names, and generated basics modules expose the expected `Error` exception and token type.
