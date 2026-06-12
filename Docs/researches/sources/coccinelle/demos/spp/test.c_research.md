# Research: sources/coccinelle/demos/spp/test.c

## Purpose
A small preprocessor/semantic-patch test that includes `test.h` and assigns `x` differently based on `__FOO__`. It is intended to be transformed or preprocessed by the `spp` demo pipeline.

## Important APIs/Data Structures
- Concrete call/definition surface includes `main`.

## Control Flow
`main` selects between `x = 1` and `x = 2` with `#ifdef __FOO__` and returns the chosen value. The branching is compile-time, not runtime.

## Dependencies
- Header-level dependencies visible in the file include `test.h`.

## Integration Points
The file participates in the `spp` preprocessing demo, either as input source, header context, or build recipe that shows how semantic-patch preprocessing is wired.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
