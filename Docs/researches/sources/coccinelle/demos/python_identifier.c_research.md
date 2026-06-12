# Research: sources/coccinelle/demos/python_identifier.c

## Purpose
A Python identifier demo containing several callee names with common prefixes such as `one`, `one_more`, and `another_one`. It is useful for scripts that classify or filter identifiers by naming pattern.

## Important APIs/Data Structures
- Concrete call/definition surface includes `main`, `one`, `one_more`, `another_one`, `two`, `two_more`, `three`.

## Control Flow
The file consists of one straight-line `main` that issues six function calls with varying names and arities.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `one`, `one_more`, `another_one`, `two`, `two_more`, `three`.

## Integration Points
The file integrates as one small input in the Coccinelle demos tree and is typically paired with a `.cocci` rule, parser mode, or scripting backend that demonstrates one focused behavior.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
