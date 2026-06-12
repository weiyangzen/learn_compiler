# Research: sources/gcc/include/doubly-linked-list.h

## Purpose
This header provides a macro-generated, type-enforced doubly linked list toolkit for C code. Instead of exposing one generic runtime API, it asks each consumer to instantiate list operations for its own node type and wrapper type, giving the effect of template expansion in plain C.

## Important APIs/data structures
The contract assumes an `LTYPE` node with `prev` and `next` pointers and an `LWRAPPERTYPE` wrapper carrying `first`, `last`, and `size`. Public entry points are produced by macros such as `LINKED_LIST_DECL_APPEND`, `LINKED_LIST_DECL_REMOVE`, `LINKED_LIST_MUTATIVE_OPS_PROTOTYPE`, and `LINKED_LIST_MERGE_SORT_PROTOTYPE`. Definitions are emitted by the matching `...DEFN...` or grouped `...DECL...` macros. Sorting support is split between a public wrapper `LTYPE##_merge_sort` and a lower-level `LTYPE##_merge_sort_` working from a raw node pointer.

## Control flow
The mutating operations directly manipulate node links and wrapper metadata. `append`, `prepend`, and `insert_before` specialize edge handling for empty lists and boundaries. `pop_front`, `pop_back`, and `remove` detach nodes and repair adjacent links while decrementing `size`. `swap` rewires both neighbor links and wrapper ends, and `swap_lists` exchanges wrapper metadata wholesale. Merge sort uses a tortoise/hare split, recursively sorts both halves, and merges them by repeatedly appending the lower-valued node to an output chain; the wrapper-level sort then recomputes `last`.

## Dependencies
There are no external includes beyond the header guard; the dependency surface is structural. Callers must provide compatible wrapper/node layouts, a comparison callback for sorting, and appropriate storage duration for expanded inline/static code.

## Integration points
This header is meant to be included by other GCC sources that want zero-overhead list operations without hand-writing per-type list functions. The macro split between prototype and definition supports use across headers and translation units, and the `EXPORT` parameter lets callers choose `extern`, `static`, or no qualifier.

## Risks
Correctness depends on respecting undocumented invariants in user code: inserted nodes must begin with `prev == NULL` and `next == NULL`, wrappers must track `first/last/size`, and callers must not mix node types. Because expansion is macro-based, misuse yields compile errors or subtle list corruption rather than runtime type checks. `remove` treats `node->prev == NULL` as "front node", so a detached or malformed node can damage the list.

## Test/build signals
The header is self-contained and heavily comment-driven, which suggests it is intended for broad reuse. Build-time validation comes from macro expansion against caller-provided types. There are no inline assertions or tests here, so consumers need unit or integration coverage around edge cases like empty lists, singleton lists, swaps involving endpoints, and merge-sort stability.
