# Research: sources/gcc/gcc/m2/gm2-libs-iso/ShortComplexMath.def

## Purpose
`ShortComplexMath` exists to mathematical functions for the type SHORTCOMPLEX.

## Important APIs/data structures
- Constant surface: `i, one, zero`.
- Procedure/API entry points: `abs`, `arg`, `conj`, `power`, `sqrt`, `exp`, `ln`, `sin`, ....
- Source comments highlight: `abs` Returns the length of z; `arg` Returns the angle that z subtends to the positive real axis; `conj` Returns the complex conjugate of z; `sqrt` Returns the principal square root of z.

## Control flow
- The interface is organized in source order around `abs, arg, conj, power, sqrt, exp, ln, sin, cos, tan, ...`.
- Because this is a `.def` interface, the main flow signal comes from grouped declarations and the comments above them, not from executable statements.
- Commented routines such as `abs, arg, conj, sqrt, exp, ln, ...` provide the strongest hints about preconditions, result channels, and expected call sequencing.

## Dependencies
- The file declares no direct Modula-2 imports, so its dependencies are implicit in builtins, the runtime, or the eventual implementation module.
- Placement under `gm2-libs-iso` indicates the interface is part of the ISO-facing library surface and is expected to compose with adjacent ISO modules.

## Integration points
- `ShortComplexMath` is intended to be imported by peer modules that need the contract declared here without depending on implementation details.
- External code binds to the interface through `abs, arg, conj, power, sqrt, exp, ln, sin, ...` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- The main risk is semantic drift between this interface contract and its implementation, because the `.def` file itself cannot enforce behavior.

## Test/build signals
- The GNU runtime header shows the file ships as part of the GCC/GNU Modula-2 runtime, so successful library builds must keep this contract linkable across supported targets.
- A basic regression harness would at minimum compile a client that imports `ShortComplexMath` and touches representative entry points such as `abs, arg, conj, power, sqrt, ...`.
