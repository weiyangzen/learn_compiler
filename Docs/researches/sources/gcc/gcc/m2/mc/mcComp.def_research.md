# Research: sources/gcc/gcc/m2/mc/mcComp.def

## Purpose
mcComp.def provides a procedure which coordinates all passes of mc. In practice, this file contributes one narrow piece of the GNU Modula-2 bootstrap compiler or runtime rather than standing alone.

## Important APIs/Data Structures
Exports include `compile`, `getPassNo`.

## Control Flow
The module sits above individual passes: callers provide one source string, `compile` coordinates the six-pass flow, and `getPassNo` exposes coarse-grained phase state to peers.

## Dependencies
Modula-2 imports tie it to `DynamicStrings: String`. The closest companion interface/implementation is `sources/gcc/gcc/m2/mc-boot/GmcComp.h`.

## Integration Points
Integration is primarily through generated module linkage: peers include or import this file's declarations and call into them during bootstrap compilation.

## Risks
The main risk is interface drift: these generated declarations must remain consistent with their Modula-2 sources and any companion bootstrap C/C++ implementation.

## Test/Build Signals
There are no self-contained tests in this file; the strongest local signal is whether downstream modules compile cleanly against the declared interface.
