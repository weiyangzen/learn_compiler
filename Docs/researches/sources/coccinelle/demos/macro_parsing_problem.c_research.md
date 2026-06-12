# Research: sources/coccinelle/demos/macro_parsing_problem.c

## Purpose
A stress file for parser heuristics around macro-expanded statements that lack a trailing semicolon. It repeats the same malformed-looking pattern many times to make parser behavior obvious and reproducible.

## Important APIs/Data Structures
- Concrete call/definition surface includes `main`, `MALLOC`.

## Control Flow
Each repeated `main` function assigns `char *buf = MALLOC(3)` without a terminating semicolon and then returns. The repetition is deliberate so heuristics can be tested across many identical failures or recoveries.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `MALLOC`.

## Integration Points
The file integrates as one small input in the Coccinelle demos tree and is typically paired with a `.cocci` rule, parser mode, or scripting backend that demonstrates one focused behavior.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
