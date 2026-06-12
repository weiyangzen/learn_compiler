# Research: sources/flex/examples/fastwc/wc4.l

## Purpose
This version extends the multi-word optimization by also capturing newline-terminated variants of the aggregate rules, aiming for the fastest lexer in the sequence by minimizing fallback handling.

## Important APIs/data structures
- Reuses `ws`, `nonws`, `word`, and `words`.
- Adds paired rules for aggregate matches with and without trailing newline.

## Control flow
- Rules match one to four words, optionally with a final newline, and update `wc`, `cc`, and `lc` in one action.
- Residual whitespace and newline-only sequences are handled by fallback rules.
- EOF prints totals and terminates.

## Dependencies
- Depends on flex rule ordering and DFA construction for efficient aggregate matching.

## Integration points
- Represents the “fastest” intended design point in the example series.
- Useful for contrasting with `wc5.l`, where a small pattern change introduces a performance hazard.

## Risks
- Rule explosion trades readability for throughput.
- Any mismatch between word-group counts and action increments would silently skew totals.

## Test/build signals
- The file comment explicitly brands this as the fastest variant, making it a reference point for performance-focused discussion.
