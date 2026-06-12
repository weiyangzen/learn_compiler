# Research: sources/gcc/gcc/m2/gm2-libs-iso/RTgen.def

## Purpose
`RTgen` exists to title : RTgen Author : Gaius Mulley System : GNU Modula-2 Date : Mon Sep 22 18:15:35 2008 Revision : $Version$ Description: provides a generic device interface between ISO channels and the underlying PIM style FIO procedure calls.

## Important APIs/data structures
- Type layer: `ChanDev, DeviceType`.
- Procedure/API entry points: `InitChanDev`, `KillChanDev`, `RaiseEOFinLook`, `RaiseEOFinSkip`, `doLook`, `doSkip`, `doSkipLook`, `doWriteLn`, ....
- Source comments highlight: `KillChanDev` RaiseEOFinLook - returns TRUE if the Look procedure should raise an exception if it sees end of file.; `RaiseEOFinLook` RaiseEOFinSkip - returns TRUE if the Skip procedure should raise an exception if it sees end of file..

## Control flow
- The interface is organized in source order around `InitChanDev, KillChanDev, RaiseEOFinLook, RaiseEOFinSkip, doLook, doSkip, doSkipLook, doWriteLn, doReadText, doWriteText, ...`.
- Because this is a `.def` interface, the main flow signal comes from grouped declarations and the comments above them, not from executable statements.
- Commented routines such as `KillChanDev, RaiseEOFinLook` provide the strongest hints about preconditions, result channels, and expected call sequencing.

## Dependencies
- Declared module dependencies: `RTgenif (GenDevIF), IOLink (DeviceId, DeviceTablePtr), IOConsts (ReadResults), SYSTEM (ADDRESS)`.
- Placement under `gm2-libs-iso` indicates the interface is part of the ISO-facing library surface and is expected to compose with adjacent ISO modules.

## Integration points
- `RTgen` is intended to be imported by peer modules that need the contract declared here without depending on implementation details.
- Its integration edges are visible in the imported types and modules: `RTgenif (GenDevIF), IOLink (DeviceId, DeviceTablePtr), IOConsts (ReadResults), SYSTEM (ADDRESS)`.
- External code binds to the interface through `InitChanDev, KillChanDev, RaiseEOFinLook, RaiseEOFinSkip, doLook, doSkip, doSkipLook, doWriteLn, ...` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- Opaque or underspecified types such as `ChanDev, DeviceType` make correct ownership and lifetime rules dependent on external documentation or the implementation body.

## Test/build signals
- The GNU runtime header shows the file ships as part of the GCC/GNU Modula-2 runtime, so successful library builds must keep this contract linkable across supported targets.
- Import lists provide an immediate smoke-test hint: if dependent modules such as the imported channel, runtime, or system units fail to build, this interface cannot be compiled or exercised meaningfully.
- A basic regression harness would at minimum compile a client that imports `RTgen` and touches representative entry points such as `InitChanDev, KillChanDev, RaiseEOFinLook, RaiseEOFinSkip, doLook, ...`.
- The presence of low-level attributes, signal hooks, or raw addresses suggests cross-target build and runtime smoke tests are more valuable than pure syntax checks.
