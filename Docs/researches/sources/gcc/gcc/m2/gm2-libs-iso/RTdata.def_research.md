# Research: sources/gcc/gcc/m2/gm2-libs-iso/RTdata.def

## Purpose
`RTdata` exists to title : RTdata Author : Gaius Mulley System : GNU Modula-2 Date : Fri Sep 26 17:19:15 2008 Revision : $Version$ Description: provides a mechanism whereby devices can store data attached to a device.

## Important APIs/data structures
- Type layer: `ModuleId, FreeProcedure`.
- Procedure/API entry points: `MakeModuleId`, `InitData`, `GetData`, `KillData`.
- Source comments highlight: `MakeModuleId` InitData - adds, datum, to the device, d. The datum is associated with ModuleID, m..

## Control flow
- The interface is organized in source order around `MakeModuleId, InitData, GetData, KillData`.
- Because this is a `.def` interface, the main flow signal comes from grouped declarations and the comments above them, not from executable statements.
- Commented routines such as `MakeModuleId` provide the strongest hints about preconditions, result channels, and expected call sequencing.

## Dependencies
- Declared module dependencies: `SYSTEM (ADDRESS), IOLink (DeviceTablePtr)`.
- Placement under `gm2-libs-iso` indicates the interface is part of the ISO-facing library surface and is expected to compose with adjacent ISO modules.

## Integration points
- `RTdata` is intended to be imported by peer modules that need the contract declared here without depending on implementation details.
- Its integration edges are visible in the imported types and modules: `SYSTEM (ADDRESS), IOLink (DeviceTablePtr)`.
- External code binds to the interface through `MakeModuleId, InitData, GetData, KillData` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- Opaque or underspecified types such as `ModuleId, FreeProcedure` make correct ownership and lifetime rules dependent on external documentation or the implementation body.
- Several APIs mutate caller-owned storage directly, so buffer sizing and aliasing discipline matter.

## Test/build signals
- The GNU runtime header shows the file ships as part of the GCC/GNU Modula-2 runtime, so successful library builds must keep this contract linkable across supported targets.
- Import lists provide an immediate smoke-test hint: if dependent modules such as the imported channel, runtime, or system units fail to build, this interface cannot be compiled or exercised meaningfully.
- A basic regression harness would at minimum compile a client that imports `RTdata` and touches representative entry points such as `MakeModuleId, InitData, GetData, KillData`.
- The presence of low-level attributes, signal hooks, or raw addresses suggests cross-target build and runtime smoke tests are more valuable than pure syntax checks.
