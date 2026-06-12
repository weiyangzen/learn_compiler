# Research: sources/coccinelle/demos/pycocci.c

## Purpose
A Python-script demo with fixed-size arrays and intentionally suspicious loop bounds. It offers scripting backends both data-flow structure and likely out-of-bounds patterns to inspect.

## Important APIs/Data Structures
- Concrete call/definition surface includes `foo`, `main`, `printf`.

## Control Flow
`foo` writes one element of a local array. `main` declares two arrays, fills them in a `for (i = 0; i <= 20; ++i)` loop, then prints part of `buf` in a second loop with the same bound, making the off-by-one behavior visible.

## Dependencies
- Header-level dependencies visible in the file include `stdio.h`.

## Integration Points
The file integrates as one small input in the Coccinelle demos tree and is typically paired with a `.cocci` rule, parser mode, or scripting backend that demonstrates one focused behavior.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
