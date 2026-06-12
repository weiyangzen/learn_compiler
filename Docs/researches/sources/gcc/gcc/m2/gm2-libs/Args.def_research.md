# Research: sources/gcc/gcc/m2/gm2-libs/Args.def

## Purpose
`Args` exists to args.def provide access to command line arguments.

## Important APIs/data structures
- qualified export surface includes GetArg, Narg.
- Procedure/API entry points: `GetArg`, `Narg`.

## Control flow
- The interface is organized in source order around `GetArg, Narg`.
- Because this is a `.def` interface, the main flow signal comes from grouped declarations and the comments above them, not from executable statements.

## Dependencies
- The file declares no direct Modula-2 imports, so its dependencies are implicit in builtins, the runtime, or the eventual implementation module.
- Placement under `gm2-libs` suggests it is a general GNU Modula-2 support module used outside the strict ISO compatibility layer.

## Integration points
- `Args` is typically consumed as a utility layer for argument handling, string/data conversion, random values, or environment access.
- External code binds to the interface through `GetArg, Narg` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- Conversion and string/argument utilities are sensitive to bounds, encoding assumptions, and caller-provided buffer sizes.
- Several APIs mutate caller-owned storage directly, so buffer sizing and aliasing discipline matter.

## Test/build signals
- The GNU runtime header shows the file ships as part of the GCC/GNU Modula-2 runtime, so successful library builds must keep this contract linkable across supported targets.
- A basic regression harness would at minimum compile a client that imports `Args` and touches representative entry points such as `GetArg, Narg`.
