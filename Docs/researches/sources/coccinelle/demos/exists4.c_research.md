# Research: sources/coccinelle/demos/exists4.c

## Purpose
A stronger existence sample where `bar` contains both `b()` and `c()`, while `main` keeps the guarded `c()` from the earlier examples. This lets a semantic patch compare matches across multiple functions and across unconditional versus conditional sites.

## Important APIs/Data Structures
- Concrete call/definition surface includes `bar`, `b`, `c`, `main`.

## Control Flow
The helper path is linear and always reaches both calls. `main` still gates `c()` behind `if (a > 5)`, so the file combines both unconditional and guarded realizations of the same call pair.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `bar`, `b`, `c`.

## Integration Points
The file integrates as one small input in the Coccinelle demos tree and is typically paired with a `.cocci` rule, parser mode, or scripting backend that demonstrates one focused behavior.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
