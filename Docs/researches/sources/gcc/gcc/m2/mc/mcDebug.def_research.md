# Research: sources/gcc/gcc/m2/mc/mcDebug.def

## Purpose
mcDebug.def provides simple assert and writeDebug facility. In practice, this file contributes one narrow piece of the GNU Modula-2 bootstrap compiler or runtime rather than standing alone.

## Important APIs/Data Structures
Exports include `assert`, `writeDebug`.

## Control Flow
Definition modules are interface-only, so they do not contain executable control flow themselves. The exposed procedures describe the sequencing that implementation modules elsewhere in the bootstrap compiler are expected to follow.

## Dependencies
The closest companion interface/implementation is `sources/gcc/gcc/m2/mc-boot/GmcDebug.h`.

## Integration Points
It also serves as runtime support that generated or bootstrap code can call without depending directly on platform C library details.

## Risks
These routines sit on diagnostic or abort paths; failures tend to hide the original problem or terminate compilation before buffered state is flushed.

## Test/Build Signals
There are no self-contained tests in this file; the strongest local signal is whether downstream modules compile cleanly against the declared interface.
