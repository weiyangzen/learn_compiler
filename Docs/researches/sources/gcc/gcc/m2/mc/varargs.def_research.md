# Research: sources/gcc/gcc/m2/mc/varargs.def

## Purpose
varargs.def provides a basic vararg facility for GNU Modula-2. In practice, this file contributes one narrow piece of the GNU Modula-2 bootstrap compiler or runtime rather than standing alone.

## Important APIs/Data Structures
Exports include `nargs`, `arg`, `next`, `copy`, `replace`, `end`, `start1`, `start2`, `start3`, `start4`. Key data-shape declarations include `vararg ;`.

## Control Flow
Definition modules are interface-only, so they do not contain executable control flow themselves. The exposed procedures describe the sequencing that implementation modules elsewhere in the bootstrap compiler are expected to follow.

## Dependencies
Modula-2 imports tie it to `SYSTEM: BYTE`. The closest companion interface/implementation is `sources/gcc/gcc/m2/mc-boot/Gvarargs.h`.

## Integration Points
It also serves as runtime support that generated or bootstrap code can call without depending directly on platform C library details.

## Risks
The varargs wrappers depend on exact caller-provided byte widths, so mismatched sizes or stale cursors can silently reinterpret memory.

## Test/Build Signals
There are no self-contained tests in this file; the strongest local signal is whether downstream modules compile cleanly against the declared interface.
