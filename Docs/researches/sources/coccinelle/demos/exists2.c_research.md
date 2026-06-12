# Research: sources/coccinelle/demos/exists2.c

## Purpose
A control-flow variant of the existence demo where `c()` is guarded by `if (a > 5)`. The file is useful when comparing unconditional matches against path-sensitive matches.

## Important APIs/Data Structures
- Concrete call/definition surface includes `bar`, `b`, `main`, `c`.

## Control Flow
The helper `bar` is still linear, but `main` now branches before `c()`. Because `a` is initialized to `10`, the source text suggests the branch is taken, yet syntactic matching still has to respect the conditional structure.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `bar`, `b`, `c`.

## Integration Points
The file integrates as one small input in the Coccinelle demos tree and is typically paired with a `.cocci` rule, parser mode, or scripting backend that demonstrates one focused behavior.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
