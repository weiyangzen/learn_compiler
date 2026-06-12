# Research: sources/flex/tests/cxx_multiple_scanners.txt

## Purpose
This short fixture provides a state-transition sequence for the first C++ multiple-scanner test. Its `foo on bar off` structure is tuned to trigger both normal tokens and temporary start-condition pushes.

## Important APIs / Data Structures
There are no code APIs. The meaningful data shape is the ordered sequence of ordinary text surrounding `on` and `off` trigger words.

## Control Flow
A scanner reads `foo`, then sees `on` and enters a temporary state, consumes `bar` under that state, then sees `off` and returns to normal handling. In the comparison harness this fixture is often scanned alongside a second input by another scanner instance.

## Dependencies
It depends on the C++ multiple-scanner lexers, particularly `cxx_multiple_scanners_1.ll`.

## Integration Points
The file integrates with tests that verify two independent generated C++ lexer classes can maintain separate start-condition stacks and input positions simultaneously.

## Risks
The sequence is compact and only exercises one `on/off` cycle. It does not prove deep stack behavior or malformed transition handling.

## Test / Build Signals
Passing behavior means the paired scanner instance consumes the sequence without cross-talk from any concurrently running scanner object. Output is usually indirect through the harness’s final OK line.
