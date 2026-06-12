# Research: sources/gcc/gcc/m2/mc/mcOptions.def

## Purpose
mcOptions.def handles the options for mc. In practice, this file contributes one narrow piece of the GNU Modula-2 bootstrap compiler or runtime rather than standing alone.

## Important APIs/Data Structures
Exports include `handleOptions`, `getQuiet`, `getVerbose`, `getInternalDebugging`, `getCppCommandLine`, `getOutputFile`, `getExtendedOpaque`, `setDebugTopological`, `getDebugTopological`, `getHPrefix`.

## Control Flow
Definition modules are interface-only, so they do not contain executable control flow themselves. The exposed procedures describe the sequencing that implementation modules elsewhere in the bootstrap compiler are expected to follow.

## Dependencies
Modula-2 imports tie it to `DynamicStrings: String`, `FIO: File`. The closest companion interface/implementation is `sources/gcc/gcc/m2/mc-boot/GmcOptions.h`.

## Integration Points
It connects command-line setup, preprocessing, or file discovery to the rest of the bootstrap compiler pipeline.

## Risks
File-path handling is sensitive to extensions and search-order rules, so small changes can alter which source or definition module is discovered.

## Test/Build Signals
There are no self-contained tests in this file; the strongest local signal is whether downstream modules compile cleanly against the declared interface.
