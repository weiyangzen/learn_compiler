# Research: sources/gcc/gcc/m2/mc/lists.def

## Purpose
lists.def Provides an unordered list manipulation package. In practice, this file contributes one narrow piece of the GNU Modula-2 bootstrap compiler or runtime rather than standing alone.

## Important APIs/Data Structures
Exports include `initList`, `killList`, `putItemIntoList`, `getItemFromList`, `getIndexOfList`, `noOfItemsInList`, `includeItemIntoList`, `removeItemFromList`, `isItemInList`, `foreachItemInListDo`. Key data-shape declarations include `list ;`.

## Control Flow
Definition modules are interface-only, so they do not contain executable control flow themselves. The exposed procedures describe the sequencing that implementation modules elsewhere in the bootstrap compiler are expected to follow.

## Dependencies
Modula-2 imports tie it to `SYSTEM: ADDRESS`, `symbolKey: performOperation`. The closest companion interface/implementation is `sources/gcc/gcc/m2/mc-boot/Glists.h`.

## Integration Points
It participates in the compiler's naming and scope model, which other parser and code-generation modules rely on for stable identifiers.

## Risks
The main risk is interface drift: these generated declarations must remain consistent with their Modula-2 sources and any companion bootstrap C/C++ implementation.

## Test/Build Signals
There are no self-contained tests in this file; the strongest local signal is whether downstream modules compile cleanly against the declared interface.
