# Research: sources/gcc/gcc/m2/mc/nameKey.def

## Purpose
nameKey.def provides a dynamic binary tree name to key. In practice, this file contributes one narrow piece of the GNU Modula-2 bootstrap compiler or runtime rather than standing alone.

## Important APIs/Data Structures
Exports include `makeKey`, `makekey`, `getKey`, `lengthKey`, `isKey`, `writeKey`, `isSameExcludingCase`, `keyToCharStar`. Key data-shape declarations include `Name = CARDINAL ;`.

## Control Flow
Definition modules are interface-only, so they do not contain executable control flow themselves. The exposed procedures describe the sequencing that implementation modules elsewhere in the bootstrap compiler are expected to follow.

## Dependencies
Modula-2 imports tie it to `SYSTEM: ADDRESS`. The closest companion interface/implementation is `sources/gcc/gcc/m2/mc-boot/GnameKey.h`.

## Integration Points
It participates in the compiler's naming and scope model, which other parser and code-generation modules rely on for stable identifiers.

## Risks
Tree-backed lookup and deletion are order-sensitive; malformed link updates would corrupt symbol storage across later passes.

## Test/Build Signals
There are no self-contained tests in this file; the strongest local signal is whether downstream modules compile cleanly against the declared interface.
