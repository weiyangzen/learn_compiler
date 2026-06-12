# Research: sources/coccinelle/demos/plusplus1.c

## Purpose
A minimal structure declaration sample with two fields. It is useful when comparing C and C++ field-layout handling or matching simple record members.

## Important APIs/Data Structures
- Named record types appearing in the file include `x`.

## Control Flow
There is no executable control flow; the file is purely declarative.

## Dependencies
- Dependencies are implicit and come from the surrounding Coccinelle tree rather than from local imports or includes.

## Integration Points
The file integrates as one small input in the Coccinelle demos tree and is typically paired with a `.cocci` rule, parser mode, or scripting backend that demonstrates one focused behavior.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
