# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/sentenceParserAux.ml

## Purpose
This small helper module defines sentence-related types and utilities used while parsing or processing example/error sentences, including comment-preserving wrappers.

## Important APIs/Data Structures
- `type terminals = Terminal.t list`
- `type sentence = Nonterminal.t option * terminals`
- `type located_sentence = Positions.positions * sentence`
- `type 'a or_comment = Thing of 'a | Comment of string`
- Utility functions: `or_comment_iter`, `or_comment_map`, `unThing`

## Control Flow
- The utilities are simple discriminated-union handlers.
- `or_comment_iter` applies a callback only for `Thing`.
- `or_comment_map` preserves comments while transforming payloads.
- `unThing` converts a `Thing x` into `[x]` and drops comments, which is convenient when flattening mixed streams.

## Dependencies
- Opens `Grammar`.
- Uses `Positions.positions` to attach source spans to parsed sentences.

## Integration Points
- Supports tooling that must retain human comments while still extracting machine-usable sentences.
- The optional start nonterminal in `sentence` fits workflows where the default entry symbol may be implicit.

## Risks
- Comment handling is intentionally lossy in `unThing`; callers must preserve the wrapper if comments matter later.
- The module provides only low-level helpers, so policy around comment placement and sentence validation lives elsewhere.

## Test/Build Signals
- Tiny, pure helper module with no hidden state.
- The explicit `or_comment` abstraction indicates the surrounding pipeline reads annotated textual inputs rather than just raw token lists.
