# Research: sources/gcc/gcc/m2/mc/mcPrintf.def

## Purpose
mcPrintf.def provides a poor mans printf capability. In practice, this file contributes one narrow piece of the GNU Modula-2 bootstrap compiler or runtime rather than standing alone.

## Important APIs/Data Structures
Exports include `printf0`, `printf1`, `printf2`, `printf3`, `printf4`, `fprintf0`, `fprintf1`, `fprintf2`, `fprintf3`, `fprintf4`.

## Control Flow
Definition modules are interface-only, so they do not contain executable control flow themselves. The exposed procedures describe the sequencing that implementation modules elsewhere in the bootstrap compiler are expected to follow.

## Dependencies
Modula-2 imports tie it to `SYSTEM: BYTE`, `FIO: File`. The closest companion interface/implementation is `sources/gcc/gcc/m2/mc-boot/GmcPrintf.h`.

## Integration Points
It participates in the compiler's naming and scope model, which other parser and code-generation modules rely on for stable identifiers.

## Risks
The main risk is interface drift: these generated declarations must remain consistent with their Modula-2 sources and any companion bootstrap C/C++ implementation.

## Test/Build Signals
There are no self-contained tests in this file; the strongest local signal is whether downstream modules compile cleanly against the declared interface.
