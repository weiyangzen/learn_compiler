# Research: sources/coccinelle/tools/spgen/examples/inherited.c

## Purpose
Example fixture for rules involving inherited metavariables or cross-rule relationships over repeated call patterns.

## Important APIs/Data Structures
- `main(int i)` invokes `g`, `f`, `h`, `h2`, and `foo` with varying constants.
- Repeated `h(...)` calls and the nearby `h2(...)` call create similar-but-distinct identifiers.

## Control Flow
A straight-line sequence of calls gives `spgen` a compact input for inheritance and identifier-sensitive examples.

## Dependencies
Pure C snippet without includes or definitions for the called functions.

## Integration Points
Likely paired with generated rules that inherit metavariables from one rule into another or distinguish closely named identifiers.

## Risks
Contains a missing semicolon after `h(3)`, so it may be intended for illustrative parsing scenarios rather than normal compilation.

## Test/Build Signals
No explicit test harness in the file. The malformed line is itself a signal that the example is documentation-oriented rather than a normal build target.
