# Research: sources/cmake/Utilities/cmcurl/lib/slist.h

## Purpose
This header exposes the internal linked-list helpers that extend libcurl’s public `curl_slist` API with duplication and ownership-transfer append operations.

## Important APIs/data structures
- `Curl_slist_duplicate(struct curl_slist *inlist)`: deep-copy helper.
- `Curl_slist_append_nodup(struct curl_slist *list, const char *data)`: append helper that takes ownership of an allocated string.
- The file depends on the public `struct curl_slist` definition being visible from broader curl headers.

## Control flow
The header is declarative only. Its comments document the two key invariants: duplication returns a new head or `NULL`, and `append_nodup` consumes the passed string only on success.

## Dependencies
- `struct curl_slist`
- curl core type visibility through the surrounding include graph

## Integration points
- Implemented in `slist.c`.
- Used by internal code that needs semantics not provided by the public `curl_slist_append()` alone, especially ownership transfer and list cloning.

## Risks
- The contract around ownership transfer is subtle; callers must not free `data` after successful `Curl_slist_append_nodup()`.
- Because the public slist type is shared widely, any declaration mismatch would ripple outward quickly.

## Test/build signals
- Build validation is mainly signature consistency with `slist.c`.
- Runtime tests should verify that cloned lists are deep copies and that `append_nodup` preserves the caller’s string on allocation failure.
