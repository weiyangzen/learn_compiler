# Research: sources/gcc/gcc/m2/gm2-libs-log/Keyboard.def

## Purpose
`Keyboard` exists to compatibility with Logitech 3.0 Keyboard module.

## Important APIs/data structures
- qualified export surface includes Read, KeyPressed.
- Procedure/API entry points: `Read`, `KeyPressed`.
- Source comments highlight: `Read` KeyPressed - returns TRUE if a character can be read from StdIn without blocking the caller..

## Control flow
- The interface is organized in source order around `Read, KeyPressed`.
- The declaration order suggests an I/O lifecycle: open or acquire a handle, perform typed reads or writes, then finalize or inspect status through companion routines.
- Commented routines such as `Read` provide the strongest hints about preconditions, result channels, and expected call sequencing.

## Dependencies
- The file declares no direct Modula-2 imports, so its dependencies are implicit in builtins, the runtime, or the eventual implementation module.
- Placement under `gm2-libs-log` ties it to Logitech/PIM compatibility layers rather than the ISO library set.

## Integration points
- `Keyboard` is intended to be imported by peer modules that need the contract declared here without depending on implementation details.
- External code binds to the interface through `Read, KeyPressed` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- Several APIs mutate caller-owned storage directly, so buffer sizing and aliasing discipline matter.

## Test/build signals
- The GNU runtime header shows the file ships as part of the GCC/GNU Modula-2 runtime, so successful library builds must keep this contract linkable across supported targets.
- A basic regression harness would at minimum compile a client that imports `Keyboard` and touches representative entry points such as `Read, KeyPressed`.
