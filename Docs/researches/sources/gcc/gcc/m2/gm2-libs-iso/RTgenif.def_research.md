# Research: sources/gcc/gcc/m2/gm2-libs-iso/RTgenif.def

## Purpose
`RTgenif` exists to title : RTgenif Author : Gaius Mulley System : GNU Modula-2 Date : Mon Sep 22 17:13:45 2008 Revision : $Version$ Description: provides a generic interface mechanism used by RTgen. This is not an ISO module but rather a runtime support module.

## Important APIs/data structures
- Type layer: `GenDevIF, readchar, unreadchar, geterrno, readbytes, writebytes, ...`.
- Procedure/API entry points: `InitGenDevIF`, `getDID`, `doReadChar`, `doUnReadChar`, `doGetErrno`, `doRBytes`, `doWBytes`, `doWrLn`, ....
- Source comments highlight: `getDID` doReadChar - returns the next character from the generic device..

## Control flow
- The interface is organized in source order around `InitGenDevIF, getDID, doReadChar, doUnReadChar, doGetErrno, doRBytes, doWBytes, doWrLn, isEOF, isEOLN, ...`.
- Because this is a `.def` interface, the main flow signal comes from grouped declarations and the comments above them, not from executable statements.
- Commented routines such as `getDID` provide the strongest hints about preconditions, result channels, and expected call sequencing.

## Dependencies
- Declared module dependencies: `SYSTEM (ADDRESS), IOLink (DeviceId, DeviceTablePtr)`.
- Placement under `gm2-libs-iso` indicates the interface is part of the ISO-facing library surface and is expected to compose with adjacent ISO modules.

## Integration points
- `RTgenif` is intended to be imported by peer modules that need the contract declared here without depending on implementation details.
- Its integration edges are visible in the imported types and modules: `SYSTEM (ADDRESS), IOLink (DeviceId, DeviceTablePtr)`.
- External code binds to the interface through `InitGenDevIF, getDID, doReadChar, doUnReadChar, doGetErrno, doRBytes, doWBytes, doWrLn, ...` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- Opaque or underspecified types such as `GenDevIF` make correct ownership and lifetime rules dependent on external documentation or the implementation body.

## Test/build signals
- The GNU runtime header shows the file ships as part of the GCC/GNU Modula-2 runtime, so successful library builds must keep this contract linkable across supported targets.
- Import lists provide an immediate smoke-test hint: if dependent modules such as the imported channel, runtime, or system units fail to build, this interface cannot be compiled or exercised meaningfully.
- A basic regression harness would at minimum compile a client that imports `RTgenif` and touches representative entry points such as `InitGenDevIF, getDID, doReadChar, doUnReadChar, doGetErrno, ...`.
- The presence of low-level attributes, signal hooks, or raw addresses suggests cross-target build and runtime smoke tests are more valuable than pure syntax checks.
