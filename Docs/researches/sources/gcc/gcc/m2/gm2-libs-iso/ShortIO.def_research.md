# Research: sources/gcc/gcc/m2/gm2-libs-iso/ShortIO.def

## Purpose
`ShortIO` exists to input and output of short real numbers in decimal text form over specified channels. The read result is of the type IOConsts.ReadResults.

## Important APIs/data structures
- Procedure/API entry points: `ReadReal`, `WriteFloat`, `WriteEng`, `WriteFixed`, `WriteReal`.

## Control flow
- The interface is organized in source order around `ReadReal, WriteFloat, WriteEng, WriteFixed, WriteReal`.
- The declaration order suggests an I/O lifecycle: open or acquire a handle, perform typed reads or writes, then finalize or inspect status through companion routines.

## Dependencies
- Declared module dependencies: `IOChan`.
- Placement under `gm2-libs-iso` indicates the interface is part of the ISO-facing library surface and is expected to compose with adjacent ISO modules.

## Integration points
- `ShortIO` sits on a typed I/O boundary: callers import it to translate generic channels, files, or device handles into higher-level text, numeric, or stream operations.
- Its integration edges are visible in the imported types and modules: `IOChan`.
- External code binds to the interface through `ReadReal, WriteFloat, WriteEng, WriteFixed, WriteReal` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- Most routines imply external state such as files, channels, sockets, or device tables; errors will often surface through status/result side channels instead of exceptions alone.

## Test/build signals
- The GNU runtime header shows the file ships as part of the GCC/GNU Modula-2 runtime, so successful library builds must keep this contract linkable across supported targets.
- Import lists provide an immediate smoke-test hint: if dependent modules such as the imported channel, runtime, or system units fail to build, this interface cannot be compiled or exercised meaningfully.
- A basic regression harness would at minimum compile a client that imports `ShortIO` and touches representative entry points such as `ReadReal, WriteFloat, WriteEng, WriteFixed, WriteReal`.
