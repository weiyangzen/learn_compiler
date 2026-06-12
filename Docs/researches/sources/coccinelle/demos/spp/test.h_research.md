# Research: sources/coccinelle/demos/spp/test.h

## Purpose
A header companion for the `spp` demo that toggles `__FOO__` based on whether `__BAR__` is defined. It gives the preprocessing pipeline a simple macro-derivation case.

## Important APIs/Data Structures
- Preprocessor symbols defined locally include `__FOO__`.

## Control Flow
The file has only conditional macro definitions and no runtime behavior.

## Dependencies
- Dependencies are implicit and come from the surrounding Coccinelle tree rather than from local imports or includes.

## Integration Points
The file participates in the `spp` preprocessing demo, either as input source, header context, or build recipe that shows how semantic-patch preprocessing is wired.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
