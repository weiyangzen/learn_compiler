# Research: sources/coccinelle/demos/exists1.c

## Purpose
A baseline existence/ordering demo with one helper `bar` and a `main` that calls `b()` followed by an unconditional `c()`. It provides a simple positive case for rules that look for `b()` before `c()` in the same function body.

## Important APIs/Data Structures
- Concrete call/definition surface includes `bar`, `b`, `main`, `c`.

## Control Flow
Both functions are straight-line. `bar` assigns a local and calls `b()`, while `main` assigns a local, calls `b()`, then always reaches `c()` before returning.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `bar`, `b`, `c`.

## Integration Points
The file integrates as one small input in the Coccinelle demos tree and is typically paired with a `.cocci` rule, parser mode, or scripting backend that demonstrates one focused behavior.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
