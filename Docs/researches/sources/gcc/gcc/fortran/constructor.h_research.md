# Research: sources/gcc/gcc/fortran/constructor.h

## Purpose
`constructor.h` declares the Fortran constructor storage API implemented in `constructor.cc`. It exposes allocation, copy/free, insertion, lookup, traversal, and removal operations for `gfc_constructor_base` values.

## Important APIs and Data Structures
- `gfc_constructor_get` creates one `gfc_constructor` node.
- `gfc_constructor_copy` and `gfc_constructor_free` manage whole constructor bases.
- `gfc_constructor_append` / `gfc_constructor_append_expr` append nodes or expressions.
- `gfc_constructor_insert` / `gfc_constructor_insert_expr` place nodes or expressions at a requested element number.
- `gfc_constructor_lookup` and `gfc_constructor_lookup_expr` read elements by zero-based offset.
- `gfc_constructor_first` and `gfc_constructor_next` iterate in offset order.
- `gfc_constructor_remove` deletes a node from its base.
- `gfc_constructor_lookup_next` returns the next node after an offset.

## Control Flow
The header itself contains no executable control flow. Its comments define expected behavior: offsets are zero-based; lookup returns a node still owned by the constructor; append/insert return the stored node; and traversal returns `NULL` when no matching node exists.

## Dependencies
The declarations assume `gfc_constructor`, `gfc_constructor_base`, `gfc_expr`, and `locus` are already declared by the including Fortran front-end headers. The implementation depends on splay trees and GMP fields, but that is hidden from callers.

## Integration Points
This header is included by files that construct or consume Fortran initializer trees, including local files `constructor.cc`, `data.cc`, and `class.cc`. It is the narrow interface that prevents callers from depending directly on the splay-tree representation.

## Risks
- The interface accepts `int` offsets even though constructor nodes store GMP offsets/repeats internally; callers handling very large constructors need to be aware of implementation limits.
- Returned expressions are owned by the constructor base and must not be freed independently.
- Removal operates on the node’s owning base, so stale nodes after removal/free are invalid.

## Test and Build Signals
Build signals are compile-time agreement between declarations and implementation signatures. Behavioral signals come from users of the API: constructor iteration order, repeated initializer lookup, append/insert positioning, and safe freeing during initializer cleanup.
