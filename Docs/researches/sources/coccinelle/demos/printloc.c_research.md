# Research: sources/coccinelle/demos/printloc.c

## Purpose
A tiny location-printing demo with one standalone call and one assigned call to `f(12)`. It creates two occurrences of the same call site in different syntactic contexts.

## Important APIs/Data Structures
- Concrete call/definition surface includes `main`, `f`.

## Control Flow
`main` first calls `f(12)` as a statement and then stores another `f(12)` result in `x`.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `f`.

## Integration Points
The file integrates as one small input in the Coccinelle demos tree and is typically paired with a `.cocci` rule, parser mode, or scripting backend that demonstrates one focused behavior.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
