# Research: sources/gcc/gcc/m2/gm2-libs-iso/TextUtil.def

## Purpose
`TextUtil` exists to title : TextUtil Author : Gaius Mulley System : GNU Modula-2 Date : Tue May 16 18:22:44 2023 Revision : $Version$ Description: provides text manmipulation routines.

## Important APIs/data structures
- Procedure/API entry points: `SkipSpaces`, `CharAvailable`, `EofOrEoln`.
- Source comments highlight: `SkipSpaces` CharAvailable returns TRUE if IOChan.ReadResult is notKnown or allRight.; `CharAvailable` EofOrEoln returns TRUE if IOChan.ReadResult is endOfLine or endOfInput..

## Control flow
- The interface is organized in source order around `SkipSpaces, CharAvailable, EofOrEoln`.
- Because this is a `.def` interface, the main flow signal comes from grouped declarations and the comments above them, not from executable statements.
- Commented routines such as `SkipSpaces, CharAvailable` provide the strongest hints about preconditions, result channels, and expected call sequencing.

## Dependencies
- Declared module dependencies: `IOChan`.
- Placement under `gm2-libs-iso` indicates the interface is part of the ISO-facing library surface and is expected to compose with adjacent ISO modules.

## Integration points
- `TextUtil` is intended to be imported by peer modules that need the contract declared here without depending on implementation details.
- Its integration edges are visible in the imported types and modules: `IOChan`.
- External code binds to the interface through `SkipSpaces, CharAvailable, EofOrEoln` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- The main risk is semantic drift between this interface contract and its implementation, because the `.def` file itself cannot enforce behavior.

## Test/build signals
- The GNU runtime header shows the file ships as part of the GCC/GNU Modula-2 runtime, so successful library builds must keep this contract linkable across supported targets.
- Import lists provide an immediate smoke-test hint: if dependent modules such as the imported channel, runtime, or system units fail to build, this interface cannot be compiled or exercised meaningfully.
- A basic regression harness would at minimum compile a client that imports `TextUtil` and touches representative entry points such as `SkipSpaces, CharAvailable, EofOrEoln`.
