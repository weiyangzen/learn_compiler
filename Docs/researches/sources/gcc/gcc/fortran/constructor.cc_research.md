# Research: sources/gcc/gcc/fortran/constructor.cc

## Purpose
`constructor.cc` implements storage and navigation for Fortran array and structure constructor elements. Constructors are stored in a splay tree keyed by integer offsets, with each node carrying a `gfc_constructor` value and optional repeat count.

## Important APIs and Data Structures
- `gfc_constructor_get` allocates and initializes a constructor node with offset `0` and repeat `1`.
- `gfc_constructor_copy` deep-copies a constructor splay tree.
- `gfc_constructor_free` deletes a constructor base and frees all nodes through the tree destructor.
- `gfc_constructor_append` and `gfc_constructor_append_expr` insert at the next offset after the current maximum key.
- `gfc_constructor_insert` and `gfc_constructor_insert_expr` insert at a specific offset.
- `gfc_constructor_lookup` finds an exact offset or an earlier repeated constructor that covers the requested offset.
- `gfc_constructor_lookup_expr`, `gfc_constructor_first`, `gfc_constructor_next`, `gfc_constructor_remove`, and `gfc_constructor_lookup_next` provide convenience lookup and traversal.
- Important fields in each node are `expr`, `iterator`, `where`, `n.component`, `offset`, `repeat`, and `base`.

## Control Flow
Allocation initializes GMP integers and leaves expression/iterator pointers null. Insertion lazily creates a splay tree base, stores the owning base pointer in the node, sets the node offset, and inserts it under that offset. Appending computes the next offset from `splay_tree_max`.

Copying creates a fresh splay tree, iterates the source tree with `splay_tree_foreach`, deep-copies expression and iterator fields, copies location/component metadata, copies `offset` and `repeat`, and reinserts the node. Freeing relies on `node_free`, which frees expression and iterator payloads and clears GMP fields.

Lookup first checks for an exact key. If absent, it checks the predecessor and returns it only when its `repeat` range covers the requested offset. Traversal uses min/successor; removal deletes the node by its current offset.

## Dependencies
The file includes `gfortran.h` and `constructor.h`, and uses GCC splay-tree helpers, `XCNEW`, `gfc_copy_expr`, `gfc_free_expr`, `gfc_copy_iterator`, `gfc_free_iterator`, and GMP `mpz_*` functions.

## Integration Points
Constructor bases are used by array constructors, structure constructors, default initializers, and DATA initialization. `data.cc` relies on lookup, insertion, repeat ranges, and traversal to build and normalize initializer trees. `class.cc` uses the API to build CLASS initializers and vtab/default constructors.

## Risks
- Tree keys are `int`/`splay_tree_key`, while offsets and repeat counts are GMP integers; large offsets can be truncated by `mpz_get_si`.
- Updating `gfc_constructor::offset` without updating the splay-tree key would break lookup; callers that mutate offsets must handle the key.
- Repeated ranges are represented by one node, so overwrites must split ranges correctly outside this file.
- `gfc_constructor_insert` asserts insertion success but does not explicitly handle replacement semantics beyond what the splay-tree implementation provides.

## Test and Build Signals
Strong signals include passing constructor-heavy array and structure initializer tests, DATA statement tests with repeated values, and no leaks or double frees from constructor copy/free paths. Build signals are successful use of the splay-tree API and no assertion failures during insert/lookup/traversal.
