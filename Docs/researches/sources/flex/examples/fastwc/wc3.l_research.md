# Research: sources/flex/examples/fastwc/wc3.l

## Purpose
This example pushes the fastwc optimization further by matching multiple words per rule, reducing transition/action overhead at the cost of more specialized patterns.

## Important APIs/data structures
- Adds macro `words {word}{ws}+`.
- Introduces rules that count 2-, 3-, and 4-word aggregates in one match.

## Control flow
- Scanner first tries larger aggregate word patterns before smaller ones.
- Each aggregate rule increments `wc` by the number of words matched and `cc` by `yyleng`.
- Fallback whitespace and newline rules remain for unmatched separators.

## Dependencies
- Depends on flex’s longest-match and rule-priority behavior to make the aggregate rules useful.

## Integration points
- Serves as a demonstration of manual DFA-friendly pattern shaping for performance.
- Precedes `wc4.l` and `wc5.l`, which show both further tuning and a regression case.

## Risks
- Larger specialized regex sets can become fragile or harder to maintain.
- Performance gains depend on input characteristics and the generated DFA avoiding problematic backtracking behavior.

## Test/build signals
- The progressive word-batching strategy marks this as an optimization case study rather than a maintainable end-state utility.
