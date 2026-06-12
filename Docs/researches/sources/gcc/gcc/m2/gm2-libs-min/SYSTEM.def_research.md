# Research: sources/gcc/gcc/m2/gm2-libs-min/SYSTEM.def

## Purpose
`SYSTEM` exists to sYSTEM.def a minimal SYSTEM module.

## Important APIs/data structures
- qualified export surface includes BITSPERBYTE, BYTESPERWORD, ADDRESS, WORD, BYTE, CSIZE_T, CSSIZE_T, COFF_T, ....
- Constant surface: `BITSPERBYTE, BYTESPERWORD`.

## Control flow
- This definition module is declarative. Its only control structure is the ordering of type, constant, and procedure declarations that an implementation module must honor.

## Dependencies
- The file declares no direct Modula-2 imports, so its dependencies are implicit in builtins, the runtime, or the eventual implementation module.
- Placement under `gm2-libs-min` shows the file is meant for tiny-link or bootstrap builds with deliberately narrow dependencies.

## Integration points
- `SYSTEM` is near the bottom of the stack; other modules use it to reach storage, builtins, or linker/runtime services that ordinary library code should not reimplement.

## Risks
- The interface exposes low-level or stateful operations, so misuse can corrupt process state, scheduling, memory, or termination behavior rather than fail locally.

## Test/build signals
- The GNU runtime header shows the file ships as part of the GCC/GNU Modula-2 runtime, so successful library builds must keep this contract linkable across supported targets.
- The presence of low-level attributes, signal hooks, or raw addresses suggests cross-target build and runtime smoke tests are more valuable than pure syntax checks.
