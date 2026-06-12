# Research: sources/flex/examples/fastwc/wc2.l

## Purpose
This second fastwc example improves on `wc1.l` by matching larger input spans per rule, reducing scanner action overhead while preserving the same output counts.

## Important APIs/data structures
- Adds macro `word  {ws}*{nonws}+`.
- Uses the same standalone `%option main noyywrap` arrangement and counters.

## Control flow
- Matches a word plus optional trailing spaces in one rule.
- Separates the cases where that aggregate token ends with a newline versus not, allowing line count updates without rescanning bytes.
- Retains fallback rules for pure whitespace runs and newline clusters.

## Dependencies
- Depends on flex macro expansion and `yyleng`.

## Integration points
- Demonstrates how pattern factoring can increase throughput in generated scanners.
- Intermediate step between the naïve `wc1.l` and more aggressively aggregated later variants.

## Risks
- More complex regexes can be harder to reason about than the first version.
- Count correctness still depends on careful partitioning between newline-terminated and non-newline patterns.

## Test/build signals
- The comment explicitly frames it as a speed improvement, making this part of a staged optimization tutorial.
