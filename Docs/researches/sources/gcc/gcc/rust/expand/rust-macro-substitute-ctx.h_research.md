# Research: sources/gcc/gcc/rust/expand/rust-macro-substitute-ctx.h

## Purpose
This header declares the substitution engine used during declarative macro transcription after a matcher has already captured fragments.

## Important APIs/Data Structures
`SubstituteCtx` owns references to the invocation token stream, transcriber token stream, fragment map, defining macro, and invocation origin. Its public API is organized around `substitute_dollar_crate`, `substitute_metavar`, `substitute_repetition`, `substitute_token`, and `substitute_tokens`. The private helper `check_repetition_amount` enforces repetition-shape consistency before expansion.

## Control Flow
The declared workflow is token driven: callers hand the full token streams to `substitute_tokens`, which delegates individual `$` forms to `substitute_token`. Repetition expansion is intentionally two-phase: validate repeat counts first, then expand with restricted submaps that expose only one repeated fragment instance per iteration.

## Dependencies
The header depends on `rust-ast.h`, `rust-macro-expand.h`, and `rust-macro.h` because it consumes token wrappers, matched-fragment containers, and macro definition AST nodes.

## Integration Points
This type is instantiated directly by `MacroExpander::transcribe_rule`. It is the bridge between matcher results stored in `MatchedFragmentContainer` trees and the parser-ready token stream consumed by `MacroInvocLexer`.

## Risks
The interface uses raw pointers for fragment-container access, so the caller-owned capture map must outlive the substitution pass. The class also assumes its `macro` token vector already represents a valid transcriber form with repetition operators and delimiters in expected positions.

## Test/Build Signals
Any declarative macro test that relies on repetition, `$crate`, nested captures, or missing metavariable diagnostics exercises this interface. The header’s comments also document the exact expectation that substitution can consume more than one token at a time, which should stay aligned with implementation tests.
