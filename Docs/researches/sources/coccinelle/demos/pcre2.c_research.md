# Research: sources/coccinelle/demos/pcre2.c

## Purpose
An expanded regex demo that combines `bar(0)`, `WINE_ERR(0)`, and `WINE_WARN(0)`. It provides multiple similar-yet-distinct tokens for more selective regular-expression rules.

## Important APIs/Data Structures
- Concrete call/definition surface includes `foo`, `bar`, `WINE_ERR`, `WINE_WARN`.

## Control Flow
The body is a flat sequence of three calls/macros with no branching.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `foo`, `bar`, `WINE_ERR`, `WINE_WARN`.

## Integration Points
The file integrates as one small input in the Coccinelle demos tree and is typically paired with a `.cocci` rule, parser mode, or scripting backend that demonstrates one focused behavior.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
