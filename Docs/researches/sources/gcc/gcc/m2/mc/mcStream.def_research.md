# Research: sources/gcc/gcc/m2/mc/mcStream.def

## Purpose
mcStream.def provides an interface to create a file from fragments. In practice, this file contributes one narrow piece of the GNU Modula-2 bootstrap compiler or runtime rather than standing alone.

## Important APIs/Data Structures
Exports include `openFrag`, `setDest`, `combine`, `removeFiles`.

## Control Flow
Definition modules are interface-only, so they do not contain executable control flow themselves. The exposed procedures describe the sequencing that implementation modules elsewhere in the bootstrap compiler are expected to follow.

## Dependencies
Modula-2 imports tie it to `FIO: File`. The closest companion interface/implementation is `sources/gcc/gcc/m2/mc-boot/GmcStream.h`.

## Integration Points
It feeds the code-emission side of the toolchain, either by formatting generated output or by coordinating fragment assembly.

## Risks
The main risk is interface drift: these generated declarations must remain consistent with their Modula-2 sources and any companion bootstrap C/C++ implementation.

## Test/Build Signals
There are no self-contained tests in this file; the strongest local signal is whether downstream modules compile cleanly against the declared interface.
