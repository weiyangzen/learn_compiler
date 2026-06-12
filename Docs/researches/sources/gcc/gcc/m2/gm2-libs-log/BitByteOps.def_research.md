# Research: sources/gcc/gcc/m2/gm2-libs-log/BitByteOps.def

## Purpose
`BitByteOps` exists to a Logitech-3.0 compatible library.

## Important APIs/data structures
- Procedure/API entry points: `GetBits`, `SetBits`, `ByteAnd`, `ByteOr`, `ByteXor`, `ByteNot`, `ByteShr`, `ByteShl`, ....
- Source comments highlight: `ByteAnd` ByteOr - returns a bitwise (left OR right); `ByteOr` ByteXor - returns a bitwise (left XOR right); `ByteXor` ByteNot - returns a byte with all bits inverted.; `ByteNot` ByteShr - returns a, byte, which has been shifted, count bits to the right..

## Control flow
- The interface is organized in source order around `GetBits, SetBits, ByteAnd, ByteOr, ByteXor, ByteNot, ByteShr, ByteShl, ByteSar, ByteRor, ...`.
- Because this is a `.def` interface, the main flow signal comes from grouped declarations and the comments above them, not from executable statements.
- Commented routines such as `ByteAnd, ByteOr, ByteXor, ByteNot, HighNibble, LowNibble` provide the strongest hints about preconditions, result channels, and expected call sequencing.

## Dependencies
- Declared module dependencies: `SYSTEM (BYTE)`.
- Placement under `gm2-libs-log` ties it to Logitech/PIM compatibility layers rather than the ISO library set.

## Integration points
- `BitByteOps` is intended to be imported by peer modules that need the contract declared here without depending on implementation details.
- Its integration edges are visible in the imported types and modules: `SYSTEM (BYTE)`.
- External code binds to the interface through `GetBits, SetBits, ByteAnd, ByteOr, ByteXor, ByteNot, ByteShr, ByteShl, ...` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- Several APIs mutate caller-owned storage directly, so buffer sizing and aliasing discipline matter.

## Test/build signals
- The GNU runtime header shows the file ships as part of the GCC/GNU Modula-2 runtime, so successful library builds must keep this contract linkable across supported targets.
- Import lists provide an immediate smoke-test hint: if dependent modules such as the imported channel, runtime, or system units fail to build, this interface cannot be compiled or exercised meaningfully.
- A basic regression harness would at minimum compile a client that imports `BitByteOps` and touches representative entry points such as `GetBits, SetBits, ByteAnd, ByteOr, ByteXor, ...`.
