# Research: sources/gcc/gcc/m2/gm2-libs-log/BitWordOps.def

## Purpose
`BitWordOps` exists to a Logitech-3.0 compatible library.

## Important APIs/data structures
- Procedure/API entry points: `GetBits`, `SetBits`, `WordAnd`, `WordOr`, `WordXor`, `WordNot`, `WordShr`, `WordShl`, ....
- Source comments highlight: `WordAnd` WordOr - returns a bitwise (left OR right); `WordOr` WordXor - returns a bitwise (left XOR right); `WordXor` WordNot - returns a word with all bits inverted.; `WordNot` WordShr - returns a, word, which has been shifted, count bits to the right..

## Control flow
- The interface is organized in source order around `GetBits, SetBits, WordAnd, WordOr, WordXor, WordNot, WordShr, WordShl, WordSar, WordRor, ...`.
- Because this is a `.def` interface, the main flow signal comes from grouped declarations and the comments above them, not from executable statements.
- Commented routines such as `WordAnd, WordOr, WordXor, WordNot, HighByte, LowByte` provide the strongest hints about preconditions, result channels, and expected call sequencing.

## Dependencies
- Declared module dependencies: `SYSTEM (WORD)`.
- Placement under `gm2-libs-log` ties it to Logitech/PIM compatibility layers rather than the ISO library set.

## Integration points
- `BitWordOps` is intended to be imported by peer modules that need the contract declared here without depending on implementation details.
- Its integration edges are visible in the imported types and modules: `SYSTEM (WORD)`.
- External code binds to the interface through `GetBits, SetBits, WordAnd, WordOr, WordXor, WordNot, WordShr, WordShl, ...` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- Several APIs mutate caller-owned storage directly, so buffer sizing and aliasing discipline matter.

## Test/build signals
- The GNU runtime header shows the file ships as part of the GCC/GNU Modula-2 runtime, so successful library builds must keep this contract linkable across supported targets.
- Import lists provide an immediate smoke-test hint: if dependent modules such as the imported channel, runtime, or system units fail to build, this interface cannot be compiled or exercised meaningfully.
- A basic regression harness would at minimum compile a client that imports `BitWordOps` and touches representative entry points such as `GetBits, SetBits, WordAnd, WordOr, WordXor, ...`.
