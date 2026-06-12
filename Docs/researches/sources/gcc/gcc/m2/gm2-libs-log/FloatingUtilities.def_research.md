# Research: sources/gcc/gcc/m2/gm2-libs-log/FloatingUtilities.def

## Purpose
`FloatingUtilities` exists to a Logitech compatible library.

## Important APIs/data structures
- qualified export surface includes Frac, Round, Float, Trunc, Fracl, Roundl, Floatl, Truncl.
- Procedure/API entry points: `Frac`, `Int`, `Round`, `Float`, `Trunc`, `Fracl`, `Intl`, `Roundl`, ....
- Source comments highlight: `Frac` Int - returns the integer part of r. It rounds the value towards zero.; `Int` Round - returns the number rounded to the nearest integer.; `Round` Float - returns a REAL value corresponding to, i.; `Float` Trunc - round to the nearest integer not larger in absolute value..

## Control flow
- The interface is organized in source order around `Frac, Int, Round, Float, Trunc, Fracl, Intl, Roundl, Floatl, Truncl`.
- Because this is a `.def` interface, the main flow signal comes from grouped declarations and the comments above them, not from executable statements.
- Commented routines such as `Frac, Int, Round, Float, Trunc, Fracl, ...` provide the strongest hints about preconditions, result channels, and expected call sequencing.

## Dependencies
- The file declares no direct Modula-2 imports, so its dependencies are implicit in builtins, the runtime, or the eventual implementation module.
- Placement under `gm2-libs-log` ties it to Logitech/PIM compatibility layers rather than the ISO library set.

## Integration points
- `FloatingUtilities` is intended to be imported by peer modules that need the contract declared here without depending on implementation details.
- External code binds to the interface through `Frac, Int, Round, Float, Trunc, Fracl, Intl, Roundl, ...` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- The main risk is semantic drift between this interface contract and its implementation, because the `.def` file itself cannot enforce behavior.

## Test/build signals
- The GNU runtime header shows the file ships as part of the GCC/GNU Modula-2 runtime, so successful library builds must keep this contract linkable across supported targets.
- A basic regression harness would at minimum compile a client that imports `FloatingUtilities` and touches representative entry points such as `Frac, Int, Round, Float, Trunc, ...`.
