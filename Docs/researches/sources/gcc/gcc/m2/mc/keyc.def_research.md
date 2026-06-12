# Research: sources/gcc/gcc/m2/mc/keyc.def

## Purpose
keyc.def provides an interface to emitting symbols which. In practice, this file contributes one narrow piece of the GNU Modula-2 bootstrap compiler or runtime rather than standing alone.

## Important APIs/Data Structures
Exports include `useGccTree`, `useGccLocation`, `useUnistd`, `useThrow`, `useStorage`, `useFree`, `useMalloc`, `useProc`, `useTrue`, `useFalse`.

## Control Flow
Definition modules are interface-only, so they do not contain executable control flow themselves. The exposed procedures describe the sequencing that implementation modules elsewhere in the bootstrap compiler are expected to follow.

## Dependencies
Modula-2 imports tie it to `mcPretty: pretty`, `DynamicStrings: String`, `decl: node`, `nameKey: Name`. The closest companion interface/implementation is `sources/gcc/gcc/m2/mc-boot/Gkeyc.h`.

## Integration Points
It participates in the compiler's naming and scope model, which other parser and code-generation modules rely on for stable identifiers. It feeds the code-emission side of the toolchain, either by formatting generated output or by coordinating fragment assembly. It is part of the C/C++ emission surface, where parser-derived declarations are turned into generated bootstrap code.

## Risks
The main risk is interface drift: these generated declarations must remain consistent with their Modula-2 sources and any companion bootstrap C/C++ implementation.

## Test/Build Signals
There are no self-contained tests in this file; the strongest local signal is whether downstream modules compile cleanly against the declared interface.
