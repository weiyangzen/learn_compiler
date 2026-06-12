# Research: sources/coccinelle/demos/sgrep/simple.c

## Purpose
A semantic-grep demo with both a target `main` and a non-target `notmain`. It provides nested-call syntax in `foo(f(1),2)` plus independent `f` calls for match filtering.

## Important APIs/Data Structures
- Concrete call/definition surface includes `main`, `foo`, `f`, `g`, `notmain`.

## Control Flow
`main` calls `foo(f(1),2)`, then `f(2)` and `g(3)`. `notmain` separately calls `f(3)` and `f(4)`, allowing name-based scope restrictions.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `foo`, `f`, `g`, `notmain`.

## Integration Points
The file integrates with semantic-grep demos under `sources/coccinelle/demos/sgrep`, where `spatch` is used in search mode rather than full transformation mode.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
