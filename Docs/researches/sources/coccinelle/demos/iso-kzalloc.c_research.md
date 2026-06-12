# Research: sources/coccinelle/demos/iso-kzalloc.c

## Purpose
A tiny allocation-style demo that writes two algebraically equivalent `kzalloc` size expressions. It is intended for isomorphism checks that canonicalize `N * sizeof(T)` forms.

## Important APIs/Data Structures
- Concrete call/definition surface includes `main`, `kzalloc`.

## Control Flow
`main` makes two allocation calls back-to-back and exits. There are no guards or uses of the returned memory because the expression shape is the point of the demo.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `kzalloc`.

## Integration Points
The file integrates as one small input in the Coccinelle demos tree and is typically paired with a `.cocci` rule, parser mode, or scripting backend that demonstrates one focused behavior.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
