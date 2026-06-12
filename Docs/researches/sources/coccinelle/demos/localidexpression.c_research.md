# Research: sources/coccinelle/demos/localidexpression.c

## Purpose
A minimal scoping demo that combines a global `x`, parameter `y`, and local `z` in one expression. It exists for rules that distinguish local identifier expressions from globals or parameters.

## Important APIs/Data Structures
- Concrete call/definition surface includes `main`.

## Control Flow
`main` declares `z` and immediately returns `x + y + z`. There is no branching; the entire point is the mixed variable provenance inside one expression.

## Dependencies
- Dependencies are implicit and come from the surrounding Coccinelle tree rather than from local imports or includes.

## Integration Points
The file integrates as one small input in the Coccinelle demos tree and is typically paired with a `.cocci` rule, parser mode, or scripting backend that demonstrates one focused behavior.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
