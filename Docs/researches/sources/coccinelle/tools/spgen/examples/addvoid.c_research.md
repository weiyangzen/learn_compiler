# Research: sources/coccinelle/tools/spgen/examples/addvoid.c

## Purpose
Small C example used to exercise `spgen` or SmPL generation against a file containing both a no-argument definition and a prototype/body pair.

## Important APIs/Data Structures
- `int main()`
- Prototype `void function();`
- Definition `void function()`

## Control Flow
The sample returns from `main`, then provides a declaration and definition pair for `function`, giving a compact target for matching declaration/body patterns.

## Dependencies
Pure C snippet; no local includes.

## Integration Points
Likely consumed by `spgen` examples, documentation, or regression assets to show rule generation over basic function forms.

## Risks
The snippet is intentionally incomplete and not representative of production code; it is useful as a pattern target, not as a standalone program.

## Test/Build Signals
No build metadata here. Its value is as an input fixture for manual or automated `spgen` examples.
