# Research: sources/coccinelle/demos/orgmode.c

## Purpose
A placeholder demo containing only `f(12)` in `main`. Its tiny size makes it suitable for output-format experiments such as org-mode emission where code complexity is irrelevant.

## Important APIs/Data Structures
- Concrete call/definition surface includes `main`, `f`.

## Control Flow
There is a single call and no branching.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `f`.

## Integration Points
The file integrates as one small input in the Coccinelle demos tree and is typically paired with a `.cocci` rule, parser mode, or scripting backend that demonstrates one focused behavior.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
