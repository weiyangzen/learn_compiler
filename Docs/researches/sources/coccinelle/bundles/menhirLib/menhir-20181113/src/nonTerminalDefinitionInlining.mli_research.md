# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/nonTerminalDefinitionInlining.mli

## Purpose
`nonTerminalDefinitionInlining.mli` publishes the grammar-to-grammar `%inline` expansion pass over unparameterized syntax.

## Important APIs/data structures
Its sole API is `inline : grammar -> grammar`. The comment states the semantic contract: traverse the grammar and inline definitions marked `%inline`.

## Control flow
The signature implies a whole-grammar normalization pass rather than per-rule transformation. Callers hand over a fully built unparameterized grammar and receive a rewritten grammar with inline definitions expanded away.

## Dependencies
It depends on `UnparameterizedSyntax`.

## Integration points
This pass sits after unparameterized grammar construction and after keyword normalization, and before later backend-oriented analyses.

## Risks
The API surface is tiny but hides a semantically invasive transformation. Any caller that assumes inline definitions still exist after this pass will break.

## Test/build signals
Good coverage comes from grammars with `%inline`, precedence annotations, `%on_error_reduce`, and positional actions.
