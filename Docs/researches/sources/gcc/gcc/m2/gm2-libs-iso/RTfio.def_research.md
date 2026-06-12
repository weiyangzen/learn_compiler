# Research: sources/gcc/gcc/m2/gm2-libs-iso/RTfio.def

## Purpose
`RTfio` exists to title : RTfio Author : Gaius Mulley System : GNU Modula-2 Date : Wed Sep 24 11:54:58 2008 Revision : $Version$ Description: provides default FIO based methods for the RTgenif procedures. These will be used by StreamFile, SeqFile, StdChans, TermFile and RndFile.

## Important APIs/data structures
- Procedure/API entry points: `doreadchar`, `dounreadchar`, `dogeterrno`, `dorbytes`, `dowbytes`, `dowriteln`, `iseof`, `iseoln`, ....

## Control flow
- The interface is organized in source order around `doreadchar, dounreadchar, dogeterrno, dorbytes, dowbytes, dowriteln, iseof, iseoln, iserror`.
- Because this is a `.def` interface, the main flow signal comes from grouped declarations and the comments above them, not from executable statements.

## Dependencies
- Declared module dependencies: `SYSTEM (ADDRESS), IOLink (DeviceTablePtr), RTgenif (GenDevIF)`.
- Placement under `gm2-libs-iso` indicates the interface is part of the ISO-facing library surface and is expected to compose with adjacent ISO modules.

## Integration points
- `RTfio` sits on a typed I/O boundary: callers import it to translate generic channels, files, or device handles into higher-level text, numeric, or stream operations.
- Its integration edges are visible in the imported types and modules: `SYSTEM (ADDRESS), IOLink (DeviceTablePtr), RTgenif (GenDevIF)`.
- External code binds to the interface through `doreadchar, dounreadchar, dogeterrno, dorbytes, dowbytes, dowriteln, iseof, iseoln, ...` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- Most routines imply external state such as files, channels, sockets, or device tables; errors will often surface through status/result side channels instead of exceptions alone.

## Test/build signals
- The GNU runtime header shows the file ships as part of the GCC/GNU Modula-2 runtime, so successful library builds must keep this contract linkable across supported targets.
- Import lists provide an immediate smoke-test hint: if dependent modules such as the imported channel, runtime, or system units fail to build, this interface cannot be compiled or exercised meaningfully.
- A basic regression harness would at minimum compile a client that imports `RTfio` and touches representative entry points such as `doreadchar, dounreadchar, dogeterrno, dorbytes, dowbytes, ...`.
- The presence of low-level attributes, signal hooks, or raw addresses suggests cross-target build and runtime smoke tests are more valuable than pure syntax checks.
