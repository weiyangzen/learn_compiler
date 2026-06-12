# Research: sources/coccinelle/demos/format.c

## Purpose
A compact corpus of format-string literals passed to `foo`. The strings vary in placeholder counts and types, making the file useful for demos around format parsing and argument consistency checks.

## Important APIs/Data Structures
- Concrete call/definition surface includes `main`, `foo`.

## Control Flow
`main` performs five direct calls, each differing only by the literal format string. There is no branching; the sample surface is entirely in the string contents.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `foo`.

## Integration Points
The file integrates as one small input in the Coccinelle demos tree and is typically paired with a `.cocci` rule, parser mode, or scripting backend that demonstrates one focused behavior.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
