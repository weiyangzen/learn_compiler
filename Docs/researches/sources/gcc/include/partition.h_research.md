# Research: sources/gcc/include/partition.h

## Purpose
This header declares a partition data structure for consecutive integers, supporting disjoint-set style class discovery and union operations. The design favors constant-time class lookup and amortized `O(N log N)` total union behavior by tracking class sizes.

## Important APIs/Data Structures
`struct partition_elem` stores the circular-list link for a class, the current canonical representative in `class_element`, and `class_count` when the element is the class representative. `struct partition_def` stores `num_elements` plus a trailing array of `elements`; the public handle type is `partition`.

The API surface is small: `partition_new`, `partition_delete`, `partition_union`, `partition_print`, and the macro `partition_find(partition__, element__)`, which returns the cached canonical representative directly from the element table.

## Control Flow
Creation allocates a partition over a fixed integer range. Reads are intended to go through `partition_find`, which is constant-time because each element stores its current representative. Mutations happen through `partition_union`, which must merge two circular lists, choose or preserve a canonical element, and update representative metadata across the affected class. `partition_print` exposes the current grouping for debugging or diagnostics.

## Dependencies
The file depends on `ansidecl.h` for portability macros and `<stdio.h>` for the print interface. It contains only declarations; all list-manipulation logic lives in the corresponding implementation unit.

## Integration Points
This is a lightweight GCC utility for analyses that need equivalence classes over dense integer IDs rather than arbitrary keys. Callers integrate by managing element numbering externally and by treating the representative integer as the stable public identity of each class.

## Risks
There is no bounds-checking interface in the header, so out-of-range element IDs would become memory-safety bugs in the implementation. Because `partition_find` is a macro, callers also inherit direct structure layout dependency. The fixed-size, consecutive-integer model means it is unsuitable for sparse or dynamically expanding universes without a wrapper.

## Test/Build Signals
The trailing-array allocation pattern and macro-based `find` imply ABI sensitivity between header and implementation. `partition_print(FILE*)` is a built-in debugging signal, suggesting tests can assert class layout textually or at least exercise observable partition state after unions.
