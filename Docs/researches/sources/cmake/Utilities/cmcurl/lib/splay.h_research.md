# Research: sources/cmake/Utilities/cmcurl/lib/splay.h

## Purpose
Declares curl's splay-tree node type and the small API used for time-ordered scheduling structures.

## Important APIs/Data Structures
- `struct Curl_tree` stores binary-tree links, same-key ring links, a `struct curltime` key, and an opaque payload pointer.
- Declares `Curl_splay`, `Curl_splayinsert`, `Curl_splaygetbest`, `Curl_splayremove`, `Curl_splayset`, and `Curl_splayget`.

## Control Flow
- No executable logic is defined here.
- The header encourages callers to treat `struct Curl_tree` through function calls rather than direct manipulation, though the struct remains visible.

## Dependencies
- Includes `curl_setup.h` and `curlx/timeval.h` for portability and `struct curltime`.

## Integration Points
- Shared by the splay implementation and any timer/scheduler users elsewhere in curl.
- The visible payload field makes the tree generic without templates or callbacks.

## Risks
- Because the struct is public to internal callers, code outside `splay.c` can still violate invariants by mutating links directly.
- Same-key support adds fields that callers must leave untouched unless they fully understand the implementation.

## Test/Build Signals
- No build guards or tests in the header itself.
- The API shape matches the unit-test references documented in `splay.c`.
