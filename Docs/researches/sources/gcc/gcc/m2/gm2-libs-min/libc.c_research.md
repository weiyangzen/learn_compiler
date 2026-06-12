# Research: sources/gcc/gcc/m2/gm2-libs-min/libc.c

## Purpose
`libc` exists to minimal dummy routines for linking.

## Important APIs/data structures
- Exported or file-visible routines: `abort, exit`.
- `abort` contains a loop that can spin until external state changes.
- `exit` contains a loop that can spin until external state changes.

## Control flow
- Translation unit order is ``abort`, `exit``, which is also the main execution decomposition visible from this file.
- `abort`: contains a loop that can spin until external state changes.
- `exit`: contains a loop that can spin until external state changes.

## Dependencies
- The file declares no direct Modula-2 imports, so its dependencies are implicit in builtins, the runtime, or the eventual implementation module.
- Placement under `gm2-libs-min` shows the file is meant for tiny-link or bootstrap builds with deliberately narrow dependencies.

## Integration points
- `libc` is intended to be imported by peer modules that need the contract declared here without depending on implementation details.
- As a C translation unit, it is also an ABI bridge: Modula-2 definitions and the C object file must agree on names, calling conventions, and behavior.

## Risks
- The C shim bypasses Modula-2 type checking at the implementation boundary, so signature drift or platform-specific signal/libc behavior can silently break callers.

## Test/build signals
- The GNU runtime header shows the file ships as part of the GCC/GNU Modula-2 runtime, so successful library builds must keep this contract linkable across supported targets.
- For C sources, the build signal is object-level: the file must compile into symbols that match the Modula-2-side declarations exactly.
- The presence of low-level attributes, signal hooks, or raw addresses suggests cross-target build and runtime smoke tests are more valuable than pure syntax checks.
