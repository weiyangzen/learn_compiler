# Research: sources/gcc/gcc/m2/mc-boot/Galists.h

## Purpose
This header declares the public ABI for the `alists` runtime module, a small opaque container for lists of addresses. It lets other runtime code manipulate address lists without seeing the chunked internal representation.

## Important APIs/Data Structures
`alists_alist` is an opaque `void *` handle. `alists_performOperation` wraps a callback `void (*)(void *)` for visitor-style iteration. The API surface includes constructors and destructors (`initList`, `killList`), mutators (`putItemIntoList`, `includeItemIntoList`, `removeItemFromList`), accessors (`getItemFromList`, `getIndexOfList`, `noOfItemsInList`, `isItemInList`), traversal (`foreachItemInListDo`), and structural helpers (`duplicateList`, `equalList`).

## Control Flow
The header contains declarations only. It suggests a typical flow of constructing a list, appending or deduplicating entries, querying by index or membership, optionally iterating with a callback wrapper, and finally destroying the list through a by-reference handle.

## Dependencies
It depends on `GSYSTEM.h` plus the usual generated header scaffolding from `config.h`, `system.h`, and `<stdbool.h>`. Callback support is expressed through the local `alists_performOperation` struct rather than external functional helpers.

## Integration Points
This file is the public contract used by `Galists.cc` and any runtime consumer that needs an opaque list of addresses. The `extern "C"` wrapper and opaque-handle style make it straightforward to use from generated C++ runtime code while preserving a C ABI.

## Risks
The header does not define indexing conventions, duplicate semantics, equality semantics, or null-list behavior, so those details are left to the implementation and caller assumptions. Because `alists_alist` is just `void *`, misuse by casting unrelated pointers into the API would compile without complaint.

## Test/Build Signals
The banner shows the declarations are generated from `alists.def`. The presence of a dedicated callback wrapper type and opaque handle indicates this header is intended as a stable ABI surface rather than a template-style inline container, so meaningful validation depends on implementation-level tests.
