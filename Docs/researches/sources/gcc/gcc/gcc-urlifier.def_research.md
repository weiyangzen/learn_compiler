# Research: sources/gcc/gcc/gcc-urlifier.def

## Purpose
`gcc-urlifier.def` is the sorted data table of hard-coded quoted-text to documentation-suffix mappings consumed by `gcc-urlifier.cc`, primarily for GCC pragma spellings and related directives.

## Important APIs/data structures
- Each entry is emitted through the macro form `DOC_URL ("quoted text", "url suffix")`.
- The current contents map pragma strings such as `#pragma GCC diagnostic`, `#pragma GCC target`, `#pragma pack`, and `#pragma weak` to GCC manual pages or anchors.

## Control flow
- The file itself has no executable logic. Its control semantics come from inclusion into `gcc-urlifier.cc`, where it becomes the initializer for the sorted `doc_urls[]` array used by a binary search.
- The leading comment “Keep this file sorted.” is effectively an algorithmic constraint because the consumer depends on lexical order.

## Dependencies
- It depends on the consumer defining the `DOC_URL` macro before inclusion.
- Semantically tied to GCC documentation paths and anchors under `DOCUMENTATION_ROOT_URL`.

## Integration points
- Included directly into `gcc-urlifier.cc` to populate the `doc_urls[]` lookup table.
- Participates in GCC diagnostic hyperlinking for quoted pragmas and directive spellings that are not better handled through option metadata.

## Risks
- Sorting is mandatory. Adding an out-of-order entry will break binary-search lookup behavior, with failures only reliably detected in checking builds.
- Documentation anchors are stringly typed; manual renames in the GCC manual can leave stale URLs here without compiler build failures.
- Coverage is narrow and manual, so newly added pragmas need explicit table updates or they will not hyperlink.

## Test/build signals
- `gcc-urlifier.cc` selftests check that the included entries are sorted and individually discoverable.
- Build success alone does not validate anchor correctness; runtime/manual or doc-link tests are needed to confirm URLs still resolve meaningfully.
