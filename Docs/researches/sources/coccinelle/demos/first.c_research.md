# Research: sources/coccinelle/demos/first.c

## Purpose
A skeletal file declaring `one`, `two`, and `three` as empty functions. It serves as a minimal top-level inventory for name-based pattern matching.

## Important APIs/Data Structures
- Concrete call/definition surface includes `one`, `two`, `three`.

## Control Flow
There is no meaningful execution logic because every function body is empty. The file's value is the presence and spelling of the top-level function definitions.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `one`, `two`, `three`.

## Integration Points
The file integrates as one small input in the Coccinelle demos tree and is typically paired with a `.cocci` rule, parser mode, or scripting backend that demonstrates one focused behavior.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
