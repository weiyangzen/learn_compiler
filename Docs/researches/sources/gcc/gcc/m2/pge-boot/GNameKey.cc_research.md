# Research: sources/gcc/gcc/m2/pge-boot/GNameKey.cc

## Purpose
This file implements a bootstrap string interning table for GNU Modula-2. It stores each unique string once, assigns it a numeric key, supports reverse lookup through an index table, and offers a few comparison and output utilities.

## Important APIs/data structures
- `NameKey_Node` is a binary-tree node holding `Data`, `Key`, `Left`, and `Right`.
- `BinaryTree` is a sentinel-rooted binary search tree keyed by lexicographic string order.
- `KeyIndex` maps numeric keys back to the interned `char *`.
- `LastIndice` is the monotonically increasing next-key counter.
- `DoMakeKey`, `Compare`, and `FindNodeAndParentInTree` implement insertion and lookup logic.

## Control flow
- `_M2_NameKey_init` initializes the reverse index and allocates the sentinel root node.
- `MakeKey` and `makekey` copy their incoming string into allocated storage, then call `DoMakeKey`.
- `DoMakeKey` traverses the binary tree. If the string is new, it allocates a node, assigns a fresh key, stores the string in the node and `KeyIndex`, and returns the new key. If the string already exists, it deallocates the duplicate copy and returns the existing key.
- `IsKey` performs an inline tree walk without allocating temporary strings.
- Reverse lookup functions obtain the underlying `char *` via `KeyIndex`.

## Dependencies
- `GStorage.h` for allocation
- `GIndexing.h` for key-to-pointer mapping
- `GStrIO.h`, `GStdIO.h`, and `GNumberIO.h` for output paths
- `GStrLib.h`, `Glibc.h`, `GASCII.h`, and `GM2RTS.h`

## Integration points
- Any compiler or runtime phase that wants stable compact identifiers can depend on this service.
- `GOutput` uses `NameKey_KeyToCharStar` to render keys.
- `Indexing` is the critical companion module for reverse mapping.

## Risks
- The tree is unbalanced and has no self-balancing logic, so adversarial or ordered insertion patterns can degrade lookup and insertion to linear time.
- Interned strings intentionally persist for the life of the process; there is no cleanup or compaction path.
- `CharKey` hard-fails through `M2RTS_HALT` on out-of-range access.
- NULL input to `makekey` maps to `NameKey_NulName`, which is convenient but can hide missing-name bugs if callers do not distinguish sentinel from valid interned data.

## Test/build signals
- The generated code shows bootstrap-oriented performance choices such as inlined case folding and avoiding temporary `DynamicStrings`.
- A good test matrix would cover duplicate insertion, reverse lookup, case-insensitive comparison, and invalid key boundaries.
- The sentinel-root initialization and `Indexing_InitIndex(1)` are important setup invariants for any unit-level harness.
