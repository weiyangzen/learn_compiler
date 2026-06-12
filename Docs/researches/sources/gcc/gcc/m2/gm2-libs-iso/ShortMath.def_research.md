# Research: sources/gcc/gcc/m2/gm2-libs-iso/ShortMath.def

## Purpose
`ShortMath` exists to mathematical functions for the type LONGREAL.

## Important APIs/data structures
- Constant surface: `pi, exp1`.
- Procedure/API entry points: `__BUILTIN__`, `__BUILTIN__`, `__BUILTIN__`, `__BUILTIN__`, `__BUILTIN__`, `tan`, `arcsin`, `arccos`, ....
- Source comments highlight: `__BUILTIN__` Returns the positive square root of x; `__BUILTIN__` Returns the exponential of x; `__BUILTIN__` Returns the natural logarithm of x; `__BUILTIN__` Returns the sine of x.

## Control flow
- The interface is organized in source order around `__BUILTIN__, __BUILTIN__, __BUILTIN__, __BUILTIN__, __BUILTIN__, tan, arcsin, arccos, arctan, power, ...`.
- Because this is a `.def` interface, the main flow signal comes from grouped declarations and the comments above them, not from executable statements.
- Commented routines such as `__BUILTIN__, __BUILTIN__, __BUILTIN__, __BUILTIN__, __BUILTIN__, tan, ...` provide the strongest hints about preconditions, result channels, and expected call sequencing.

## Dependencies
- The file declares no direct Modula-2 imports, so its dependencies are implicit in builtins, the runtime, or the eventual implementation module.
- Placement under `gm2-libs-iso` indicates the interface is part of the ISO-facing library surface and is expected to compose with adjacent ISO modules.

## Integration points
- `ShortMath` is intended to be imported by peer modules that need the contract declared here without depending on implementation details.
- External code binds to the interface through `__BUILTIN__, __BUILTIN__, __BUILTIN__, __BUILTIN__, __BUILTIN__, tan, arcsin, arccos, ...` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- The main risk is semantic drift between this interface contract and its implementation, because the `.def` file itself cannot enforce behavior.

## Test/build signals
- The GNU runtime header shows the file ships as part of the GCC/GNU Modula-2 runtime, so successful library builds must keep this contract linkable across supported targets.
- A basic regression harness would at minimum compile a client that imports `ShortMath` and touches representative entry points such as `__BUILTIN__, __BUILTIN__, __BUILTIN__, __BUILTIN__, __BUILTIN__, ...`.
