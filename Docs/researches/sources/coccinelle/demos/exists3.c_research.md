# Research: sources/coccinelle/demos/exists3.c

## Purpose
A duplicate conditional existence sample that mirrors `exists2.c`. In the demo suite, duplicates like this are commonly used to compare rule formulations or command-line options against the same code shape.

## Important APIs/Data Structures
- Concrete call/definition surface includes `bar`, `b`, `main`, `c`.

## Control Flow
Control flow matches `exists2.c`: `main` calls `b()`, conditionally calls `c()`, and returns; `bar` only initializes a local and invokes `b()`.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `bar`, `b`, `c`.

## Integration Points
The file integrates as one small input in the Coccinelle demos tree and is typically paired with a `.cocci` rule, parser mode, or scripting backend that demonstrates one focused behavior.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
