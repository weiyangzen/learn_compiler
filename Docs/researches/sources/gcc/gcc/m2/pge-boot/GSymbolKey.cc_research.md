# Research: sources/gcc/gcc/m2/pge-boot/GSymbolKey.cc

## Purpose
This file implements a binary-search-tree map from `NameKey_Name` to unsigned symbol IDs. It is used as a lightweight symbol table for bootstrap components such as the lexer.

## Important APIs/Data Structures
The core structure is `SymbolKey_Node`, which stores `KeyName`, `KeySym`, `Left`, and `Right`. Public operations cover tree lifecycle, lookup, insertion, deletion, emptiness checks, conditional traversal, and node counting, while the tree root is a sentinel node whose `Left` child holds the real tree and whose `Right` child is asserted to remain `NULL`.

## Control Flow
Most operations begin with `FindNodeParentInTree`, which walks the BST while tracking both the current node and its parent. Insert either attaches a newly allocated node on the left or right branch, delete rewires around the victim by splicing in the rightmost node of the left subtree or the leftmost node of the right subtree, and traversal helpers recurse depth-first.

## Dependencies
The implementation depends on `GStorage.h` for allocation, `GNameKey.h` for symbol-name identities, `GAssertion.h` and `GDebug.h` for invariant checking and fatal diagnostics, and includes `GStrIO.h`/`GNumberIO.h` though those are not central to the core logic shown here.

## Integration Points
`bnflex` uses this tree to store reserved words and token kinds. The sentinel-root convention is an important hidden integration detail because external callers manage a `SymbolKey_SymbolTree` handle rather than directly manipulating nodes.

## Risks
The tree is unbalanced, so worst-case lookup and insertion are linear. Error handling is fatal for duplicate inserts and missing deletes, and the reverse-order traversal choice (`Right`, node, `Left`) means consumers expecting ascending order need to account for the implementation’s ordering.

## Test/Build Signals
Tests should cover empty-tree behavior, insert/lookup/delete across leaf and internal nodes, traversal ordering, and conditional counting. Build stability depends on consistent `NameKey_Name` ordering semantics and the sentinel-node invariants remaining intact.
