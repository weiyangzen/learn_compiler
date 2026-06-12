# Research: sources/gcc/gcc/m2/gm2-libs-min/libc.def

## Purpose
`libc` exists to a minimal interface to libc.c.

## Important APIs/data structures
- unqualified export surface includes abort, exit, printf.
- Procedure/API entry points: `abort`, `exit`, `printf`.

## Control flow
- The interface is organized in source order around `abort, exit, printf`.
- Because this is a `.def` interface, the main flow signal comes from grouped declarations and the comments above them, not from executable statements.

## Dependencies
- The file declares no direct Modula-2 imports, so its dependencies are implicit in builtins, the runtime, or the eventual implementation module.
- Placement under `gm2-libs-min` shows the file is meant for tiny-link or bootstrap builds with deliberately narrow dependencies.

## Integration points
- `libc` is intended to be imported by peer modules that need the contract declared here without depending on implementation details.
- External code binds to the interface through `abort, exit, printf` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- The main risk is semantic drift between this interface contract and its implementation, because the `.def` file itself cannot enforce behavior.

## Test/build signals
- The GNU runtime header shows the file ships as part of the GCC/GNU Modula-2 runtime, so successful library builds must keep this contract linkable across supported targets.
- A basic regression harness would at minimum compile a client that imports `libc` and touches representative entry points such as `abort, exit, printf`.
