# Research: sources/cmake/Source/cmLinkedTree.h

## Purpose
Defines a small vector-backed tree adaptor that allows persistent ancestry traversal without invalidating existing iterators when extending the tree.

## Important APIs/Data Structures
- The tree stores values in `Data` and parent links in parallel `UpPositions`.
- Nested `iterator` is a lightweight cursor whose `Position` is stored one-past-the-end and can be incremented toward the root.
- Public methods `Root`, `Push`, `Pop`, `Truncate`, `Clear`, `IsLast`, and iterator dereference/comparison form the working API.

## Control Flow
`Push` appends a new node whose parent is the provided iterator position. Iterators move upward with `operator++` by following `UpPositions`. `Pop` can reclaim storage when the popped iterator referred to the last node, while `Truncate` drops all but the root lineage.

## Dependencies
Depends only on `<cassert>`, `<vector>`, and `cmConfigure.h`.

## Integration Points
The header comment notes this is primarily for `cmState`, so it is internal infrastructure for ancestry-like state stacks rather than a general-purpose container.

## Risks
The API relies heavily on debug `assert`s for invariants and offers no release-mode bounds protection. Iterator ordering is tree-local and only partially comparable through `StrictWeakOrdered`.

## Test/Build Signals
Coverage should validate root traversal, push/pop reclaim behavior, truncation semantics, iterator validity, and persistence of earlier iterators after appends.
