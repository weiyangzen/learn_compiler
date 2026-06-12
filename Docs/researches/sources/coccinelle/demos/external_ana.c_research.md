# Research: sources/coccinelle/demos/external_ana.c

## Purpose
A demo for external analysis integration that intentionally computes zero through helper calls rather than a literal. It gives an outside analysis pass a small interprocedural constant-propagation problem and then contrasts dead versus live branches.

## Important APIs/Data Structures
- Concrete call/definition surface includes `sum`, `add4`, `main`, `printf`, `getchar`.

## Control Flow
Execution flows through `sum`, `add4`, and `main`. `main` computes `x = add4(1) - 5`, uses `if (x)` to model dead code, then derives `y` from `getchar()` so the second branch remains data-dependent and potentially live.

## Dependencies
- Header-level dependencies visible in the file include `stdio.h`.

## Integration Points
The file integrates as one small input in the Coccinelle demos tree and is typically paired with a `.cocci` rule, parser mode, or scripting backend that demonstrates one focused behavior.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
