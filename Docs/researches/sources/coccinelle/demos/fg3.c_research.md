# Research: sources/coccinelle/demos/fg3.c

## Purpose
A variant top-level fixture that places `keep()` before two separate `main` definitions. It stresses matching logic that reasons about function ordering or duplicate entry-point names.

## Important APIs/Data Structures
- Concrete call/definition surface includes `keep`, `main`.

## Control Flow
All functions are still one-line leaves. The interesting structure is the duplicate `main` declaration sequence rather than runtime branching.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `keep`.

## Integration Points
The file integrates as one small input in the Coccinelle demos tree and is typically paired with a `.cocci` rule, parser mode, or scripting backend that demonstrates one focused behavior.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
