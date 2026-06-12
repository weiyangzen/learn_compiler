# Research: sources/coccinelle/demos/foo.c

## Purpose
A small call-sequence demo containing repeated `g(); foo();` pairs. It is well suited to rules that want to detect duplicate adjacent patterns or count repeated occurrences.

## Important APIs/Data Structures
- Concrete call/definition surface includes `main`, `g`, `foo`.

## Control Flow
`main` executes four calls in fixed order with no branches or locals. Because the sequence repeats exactly, matches can be compared across two identical subsequences in one function.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `g`, `foo`.

## Integration Points
The file integrates as one small input in the Coccinelle demos tree and is typically paired with a `.cocci` rule, parser mode, or scripting backend that demonstrates one focused behavior.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
