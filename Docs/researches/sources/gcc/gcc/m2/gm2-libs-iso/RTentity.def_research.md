# Research: sources/gcc/gcc/m2/gm2-libs-iso/RTentity.def

## Purpose
`RTentity` exists to title : RTentity Author : Gaius Mulley System : GNU Modula-2 Date : Mon Sep 15 15:40:56 2008 Revision : $Version$ Description: provides a set of routines for maintaining an efficient mechanism to group opaque (or pointer) data structures together. Internally the entities are grouped together using a binary tree. It does not use Storage - and instead uses malloc, free from libc as Storage uses the module to detect erroneous deallocations.

## Important APIs/data structures
- Type layer: `Group`.
- Procedure/API entry points: `InitGroup`, `KillGroup`, `GetKey`, `PutKey`, `DelKey`, `IsIn`.

## Control flow
- The interface is organized in source order around `InitGroup, KillGroup, GetKey, PutKey, DelKey, IsIn`.
- Because this is a `.def` interface, the main flow signal comes from grouped declarations and the comments above them, not from executable statements.

## Dependencies
- Declared module dependencies: `SYSTEM`.
- Placement under `gm2-libs-iso` indicates the interface is part of the ISO-facing library surface and is expected to compose with adjacent ISO modules.

## Integration points
- `RTentity` is intended to be imported by peer modules that need the contract declared here without depending on implementation details.
- Its integration edges are visible in the imported types and modules: `SYSTEM`.
- External code binds to the interface through `InitGroup, KillGroup, GetKey, PutKey, DelKey, IsIn` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- Opaque or underspecified types such as `Group` make correct ownership and lifetime rules dependent on external documentation or the implementation body.

## Test/build signals
- The GNU runtime header shows the file ships as part of the GCC/GNU Modula-2 runtime, so successful library builds must keep this contract linkable across supported targets.
- Import lists provide an immediate smoke-test hint: if dependent modules such as the imported channel, runtime, or system units fail to build, this interface cannot be compiled or exercised meaningfully.
- A basic regression harness would at minimum compile a client that imports `RTentity` and touches representative entry points such as `InitGroup, KillGroup, GetKey, PutKey, DelKey, ...`.
- The presence of low-level attributes, signal hooks, or raw addresses suggests cross-target build and runtime smoke tests are more valuable than pure syntax checks.
