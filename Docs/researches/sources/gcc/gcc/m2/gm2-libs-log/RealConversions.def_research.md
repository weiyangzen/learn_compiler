# Research: sources/gcc/gcc/m2/gm2-libs-log/RealConversions.def

## Purpose
`RealConversions` exists to a Logitech-3.0 compatible module.

## Important APIs/data structures
- qualified export surface includes SetNoOfExponentDigits, RealToString, StringToReal, LongRealToString, StringToLongReal.
- Procedure/API entry points: `SetNoOfExponentDigits`, `RealToString`, `LongRealToString`, `StringToReal`, `StringToLongReal`.
- Source comments highlight: `SetNoOfExponentDigits` RealToString - converts a real, r, into a right justified string, str. The number of digits to the right of the decimal point is given in, digits. The value, width, represents the maximum number of characters to be used in the string, str. If digits is negative then exponent notation is used whereas if digits is positive then fixed point notation is used. If, r, is less than 0.0 then a '-' preceeds the value, str. However, if, r, is >= 0.0 a '+' is not added. If the conversion of, r, to a string requires more than, width, characters then the string, str, is set to a nul string and, ok is assigned FALSE. For fixed point notation the minimum width required is ABS(width)+8 For exponent notation the minimum width required is ABS(digits)+2+log10(magnitude). if r is a NaN then the string 'nan' is returned formatted and ok will be FALSE..

## Control flow
- The interface is organized in source order around `SetNoOfExponentDigits, RealToString, LongRealToString, StringToReal, StringToLongReal`.
- Because this is a `.def` interface, the main flow signal comes from grouped declarations and the comments above them, not from executable statements.
- Commented routines such as `SetNoOfExponentDigits` provide the strongest hints about preconditions, result channels, and expected call sequencing.

## Dependencies
- The file declares no direct Modula-2 imports, so its dependencies are implicit in builtins, the runtime, or the eventual implementation module.
- Placement under `gm2-libs-log` ties it to Logitech/PIM compatibility layers rather than the ISO library set.

## Integration points
- `RealConversions` sits on a typed I/O boundary: callers import it to translate generic channels, files, or device handles into higher-level text, numeric, or stream operations.
- External code binds to the interface through `SetNoOfExponentDigits, RealToString, LongRealToString, StringToReal, StringToLongReal` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- Most routines imply external state such as files, channels, sockets, or device tables; errors will often surface through status/result side channels instead of exceptions alone.

## Test/build signals
- The GNU runtime header shows the file ships as part of the GCC/GNU Modula-2 runtime, so successful library builds must keep this contract linkable across supported targets.
- A basic regression harness would at minimum compile a client that imports `RealConversions` and touches representative entry points such as `SetNoOfExponentDigits, RealToString, LongRealToString, StringToReal, StringToLongReal`.
