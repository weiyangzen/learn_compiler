# Research: sources/gcc/gcc/testsuite/jit.dg/test-linked-list.c
## Purpose
Verifies that libgccjit can model and use a self-referential struct type by building a doubly linked list walker.

## Important APIs/Data Structures
Defines host `struct node` for verification and constructs a matching JIT type through `gcc_jit_context_new_opaque_struct`, `gcc_jit_struct_set_fields`, and pointer-to-struct fields `prev` and `next`. Code generation uses dereference-field access and loop blocks.

## Control Flow
`create_code` first creates the opaque struct and then populates its fields so pointer self-reference is legal. It emits `test_linked_list`, which initializes `total`, loops while `n != NULL`, accumulates `n->value`, advances to `n->next`, and returns the sum. `verify_code` builds a three-node stack list and checks results for several starting points.

## Dependencies
Depends on `libgccjit.h`, `harness.h`, and standard headers for setup.

## Integration Points
This is an integration point between recursive type construction, pointer field dereference, mutable parameter lvalues, and loop CFG generation.

## Risks
Recursive type setup is easy to break if fields are attached before the opaque shell exists. The loop also relies on correct pointer null comparison and field offset layout.

## Test/Build Signals
Signals are runtime checks on four traversals: `NULL`, head, middle, and tail. A wrong layout or CFG bug immediately changes the returned totals.
