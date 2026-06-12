# Research: sources/flex/examples/fastwc/mywc.c

## Purpose
This example is a compact C implementation of `wc` used as a non-flex baseline in the fastwc example set. It counts characters, words, and lines with straightforward manual scanning.

## Important APIs/data structures
- Uses `getc`, `isgraph`, `stdin`, and integer counters `cc`, `wc`, `lc`.
- No custom structs or helper functions are defined.

## Control flow
- Reads one character at a time from stdin.
- Increments character count for every byte read.
- When a graphic character starts a word, increments word count and consumes the rest of the contiguous graphic run in an inner loop.
- Increments line count on newline and prints totals on EOF.

## Dependencies
- Depends only on stdio and ctype.

## Integration points
- Serves as a comparison point against the flex lexer examples `wc1.l` through `wc5.l`.
- Illustrates the scanning behavior that the lexer examples try to match and optimize.

## Risks
- Uses old-style implicit-`int` `main()`, reflecting historical sample code rather than modern C practice.
- Word detection is based on `isgraph`, so semantics differ slightly from whitespace-tokenization definitions some `wc` variants use.

## Test/build signals
- Its inclusion beside multiple lexer variants signals benchmarking or instructional comparison rather than production use.
- The code is intentionally small and single-purpose, useful for understanding scanner overhead tradeoffs.
