# Research: sources/gcc/gcc/m2/gm2-libs-log/RealInOut.def

## Purpose
`RealInOut` exists to a compatible RealInOut PIM 234 module.

## Important APIs/data structures
- qualified export surface includes SetNoOfDecimalPlaces, ReadReal, WriteReal, WriteRealOct, ReadLongReal, WriteLongReal, WriteLongRealOct, ReadShortReal, ....
- Constant surface: `DefaultDecimalPlaces`.
- Module state exposed through variables: `Done`.
- Procedure/API entry points: `SetNoOfDecimalPlaces`, `ReadReal`, `WriteReal`, `WriteRealOct`, `ReadLongReal`, `WriteLongReal`, `WriteLongRealOct`, `ReadShortReal`, ....
- Source comments highlight: `SetNoOfDecimalPlaces` ReadReal - reads a real number, legal syntaxes include: 100, 100.0, 100e0, 100E0, 100E-1, E2, +1E+2, 1e+2; `ReadReal` WriteReal - writes a real to the terminal. The real number is right justified and, n, is the minimum field width.; `WriteRealOct` ReadLongReal - reads a LONGREAL number, legal syntaxes include: 100, 100.0, 100e0, 100E0, 100E-1, E2, +1E+2, 1e+2; `ReadLongReal` WriteLongReal - writes a LONGREAL to the terminal. The real number is right justified and, n, is the minimum field width..

## Control flow
- The interface is organized in source order around `SetNoOfDecimalPlaces, ReadReal, WriteReal, WriteRealOct, ReadLongReal, WriteLongReal, WriteLongRealOct, ReadShortReal, WriteShortReal, WriteShortRealOct`.
- The declaration order suggests an I/O lifecycle: open or acquire a handle, perform typed reads or writes, then finalize or inspect status through companion routines.
- Commented routines such as `SetNoOfDecimalPlaces, ReadReal, WriteRealOct, ReadLongReal, WriteLongRealOct, ReadShortReal` provide the strongest hints about preconditions, result channels, and expected call sequencing.

## Dependencies
- The file declares no direct Modula-2 imports, so its dependencies are implicit in builtins, the runtime, or the eventual implementation module.
- Placement under `gm2-libs-log` ties it to Logitech/PIM compatibility layers rather than the ISO library set.

## Integration points
- `RealInOut` is intended to be imported by peer modules that need the contract declared here without depending on implementation details.
- External code binds to the interface through `SetNoOfDecimalPlaces, ReadReal, WriteReal, WriteRealOct, ReadLongReal, WriteLongReal, WriteLongRealOct, ReadShortReal, ...` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- Several APIs mutate caller-owned storage directly, so buffer sizing and aliasing discipline matter.

## Test/build signals
- The GNU runtime header shows the file ships as part of the GCC/GNU Modula-2 runtime, so successful library builds must keep this contract linkable across supported targets.
- A basic regression harness would at minimum compile a client that imports `RealInOut` and touches representative entry points such as `SetNoOfDecimalPlaces, ReadReal, WriteReal, WriteRealOct, ReadLongReal, ...`.
