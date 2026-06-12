# Research: sources/coccinelle/demos/python_regexp.c

## Purpose
A Python regex/name-matching sample with `foo`, `foo_new`, and `bar` assignment sites. It exposes related names in the same syntactic context so scripts can test selective matching.

## Important APIs/Data Structures
- Concrete call/definition surface includes `main`, `foo`, `foo_new`, `bar`.

## Control Flow
`main` assigns the results of three calls to `x` in sequence. There is no branching.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `foo`, `foo_new`, `bar`.

## Integration Points
The file integrates as one small input in the Coccinelle demos tree and is typically paired with a `.cocci` rule, parser mode, or scripting backend that demonstrates one focused behavior.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
