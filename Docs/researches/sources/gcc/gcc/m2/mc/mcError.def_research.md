# Research: sources/gcc/gcc/m2/mc/mcError.def

## Purpose
mcError.def provides an interface between the string handling modules. In practice, this file contributes one narrow piece of the GNU Modula-2 bootstrap compiler or runtime rather than standing alone.

## Important APIs/Data Structures
Exports include `internalError`, `writeFormat0`, `writeFormat1`, `writeFormat2`, `writeFormat3`, `newError`, `newWarning`, `chainError`, `errorFormat0`, `errorFormat1`. Key data-shape declarations include `error ;`.

## Control Flow
Definition modules are interface-only, so they do not contain executable control flow themselves. The exposed procedures describe the sequencing that implementation modules elsewhere in the bootstrap compiler are expected to follow.

## Dependencies
Modula-2 imports tie it to `SYSTEM: BYTE`, `DynamicStrings: String`. The closest companion interface/implementation is `sources/gcc/gcc/m2/mc-boot/GmcError.h`.

## Integration Points
Integration is primarily through generated module linkage: peers include or import this file's declarations and call into them during bootstrap compilation.

## Risks
These routines sit on diagnostic or abort paths; failures tend to hide the original problem or terminate compilation before buffered state is flushed.

## Test/Build Signals
There are no self-contained tests in this file; the strongest local signal is whether downstream modules compile cleanly against the declared interface.
