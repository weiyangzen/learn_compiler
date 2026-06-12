# Research: sources/coccinelle/demos/pcre.c

## Purpose
A regular-expression demo with one `WINE_ERR(0)` macro invocation. It gives pattern engines a simple single-hit corpus for PCRE-backed matching experiments.

## Important APIs/Data Structures
- Concrete call/definition surface includes `foo`, `WINE_ERR`.

## Control Flow
The lone function body contains one macro call and then falls off the end.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `foo`, `WINE_ERR`.

## Integration Points
The file integrates as one small input in the Coccinelle demos tree and is typically paired with a `.cocci` rule, parser mode, or scripting backend that demonstrates one focused behavior.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
