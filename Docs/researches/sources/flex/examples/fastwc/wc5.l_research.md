# Research: sources/flex/examples/fastwc/wc5.l

## Purpose
This example intentionally demonstrates how a small regex change can introduce backtracking and hurt performance. It is a cautionary counterpart to the earlier fastwc optimizations.

## Important APIs/data structures
- Same macro set as `wc3.l`.
- The critical changed rule is `{words}{word}` without the trailing `{ws}*`, marked with the inline `/* oops */` comment.

## Control flow
- Uses aggregate word rules similarly to `wc3.l`.
- Because one mid-level aggregate rule no longer absorbs trailing whitespace consistently, the matcher may need to backtrack to satisfy longer/shorter alternatives.
- Final EOF handler still prints totals.

## Dependencies
- Depends on flex’s matching strategy and generated automaton behavior.

## Integration points
- Complements `wc3.l` and `wc4.l` as a negative performance example inside the same teaching sequence.

## Risks
- The point of the example is the risk: tiny regex refactors can create hidden performance regressions while preserving functional behavior.
- Readers could mistakenly adopt it if they focus only on output correctness.

## Test/build signals
- The explicit “introduces backtracking” comment identifies this file as a didactic regression case, not an optimization target.
