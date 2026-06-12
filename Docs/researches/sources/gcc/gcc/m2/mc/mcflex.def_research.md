# Research: sources/gcc/gcc/m2/mc/mcflex.def

## Purpose
mcflex.def provides a Modula-2 definition module for the C lexical. In practice, this file contributes one narrow piece of the GNU Modula-2 bootstrap compiler or runtime rather than standing alone.

## Important APIs/Data Structures
Exports include `closeSource`, `openSource`, `getToken`, `getLineNo`, `getColumnNo`, `mcError`, `getTotalLines`.

## Control Flow
Definition modules are interface-only, so they do not contain executable control flow themselves. The exposed procedures describe the sequencing that implementation modules elsewhere in the bootstrap compiler are expected to follow.

## Dependencies
Modula-2 imports tie it to `SYSTEM: ADDRESS`. The closest companion interface/implementation is `sources/gcc/gcc/m2/mc-boot/Gmcflex.h`.

## Integration Points
It sits on the lexical front end boundary, where tokens, comments, and source positions are captured before later semantic passes.

## Risks
Lexer buffering must preserve token order, inserted-token semantics, and line metadata across passes; off-by-one bugs here would cascade broadly.

## Test/Build Signals
There are no self-contained tests in this file; the strongest local signal is whether downstream modules compile cleanly against the declared interface.
