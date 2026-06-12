# Research: sources/coccinelle/demos/spp/test2.c

## Purpose
A second tiny `spp` fixture containing one local variable assignment. It acts as a minimal secondary translation unit in the same preprocessing demo.

## Important APIs/Data Structures
- Concrete call/definition surface includes `main`.

## Control Flow
`main` declares `foo`, assigns `1000`, and returns zero with no branches.

## Dependencies
- Dependencies are implicit and come from the surrounding Coccinelle tree rather than from local imports or includes.

## Integration Points
The file participates in the `spp` preprocessing demo, either as input source, header context, or build recipe that shows how semantic-patch preprocessing is wired.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
