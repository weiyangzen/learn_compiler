# Research: sources/gcc/gcc/m2/gm2-libs-log/ErrorCode.def

## Purpose
`ErrorCode` exists to a Logitech compatible module.

## Important APIs/data structures
- qualified export surface includes SetErrorCode, GetErrorCode, ExitToOS.
- Procedure/API entry points: `SetErrorCode`, `GetErrorCode`, `ExitToOS`.
- Source comments highlight: `SetErrorCode` GetErrorCode - returns the current value to be used upon application termination.; `GetErrorCode` ExitToOS - terminate the application and exit returning the last value set by SetErrorCode to the OS..

## Control flow
- The interface is organized in source order around `SetErrorCode, GetErrorCode, ExitToOS`.
- Because this is a `.def` interface, the main flow signal comes from grouped declarations and the comments above them, not from executable statements.
- Commented routines such as `SetErrorCode, GetErrorCode` provide the strongest hints about preconditions, result channels, and expected call sequencing.

## Dependencies
- The file declares no direct Modula-2 imports, so its dependencies are implicit in builtins, the runtime, or the eventual implementation module.
- Placement under `gm2-libs-log` ties it to Logitech/PIM compatibility layers rather than the ISO library set.

## Integration points
- `ErrorCode` is intended to be imported by peer modules that need the contract declared here without depending on implementation details.
- External code binds to the interface through `SetErrorCode, GetErrorCode, ExitToOS` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- Several APIs mutate caller-owned storage directly, so buffer sizing and aliasing discipline matter.

## Test/build signals
- The GNU runtime header shows the file ships as part of the GCC/GNU Modula-2 runtime, so successful library builds must keep this contract linkable across supported targets.
- A basic regression harness would at minimum compile a client that imports `ErrorCode` and touches representative entry points such as `SetErrorCode, GetErrorCode, ExitToOS`.
