# Research: sources/binutils-gdb/include/doubly-linked-list.h

Source group: `group-000479-709279ccb789`
Grouped report: `Docs/researches/groups/group-000479-709279ccb789_research.md`

## `sources/binutils-gdb/include/doubly-linked-list.h`
- Purpose: macro-based, type-enforced doubly linked list implementation generator for C, covering mutating operations and merge sort without opaque containers.
- Important symbols/configuration: public macro families for declaration/definition/invocation (`LINKED_LIST_DECL_*`, `LINKED_LIST_DEFN_*`, `LINKED_LIST_*`); mutators append/prepend/insert/pop/remove/swap/swap-lists; sorting helpers `LINKED_LIST_MERGE_SORT*` plus private `_MERGE_SORT_*` implementation macros.
- Dependencies: no includes; depends on user-provided node type with `prev`/`next` members and wrapper type with `first`/`last`/`size`.
- Integration role: reusable header-only codegen utility for projects wanting container-specific linked lists with compile-time type naming rather than `void *` genericity.
- Risks: correctness depends entirely on structural conventions and preconditions (`new_->prev`/`next` must be `NULL`, wrapper metadata must exist); macro expansion can be hard to debug; `swap` manipulates adjacency through raw pointer rewrites and deserves edge-case scrutiny; “private” macros are only conventionally private.
- Study notes: separate the API into wrapper-aware operations and raw-node merge-sort internals. The merge sort implementation is straightforward turtle/hare split plus stable merge, but wrapper `last` is recomputed with a full traversal.
