# Research: sources/gcc/gcc/m2/gm2-gcc/m2spellcheck.cc

## Purpose
`m2spellcheck.cc` wraps GCC’s string-similarity helper behind a small GNU Modula-2-owned candidate container. It provides allocation, population, lookup, and recycling for suggestion lists.

## Important APIs/data structures
- Public API:
  - `m2spellcheck_InitCandidates`
  - `m2spellcheck_Push`
  - `m2spellcheck_KillCandidates`
  - `m2spellcheck_FindClosestCharStar`
- Internal `Candidates` struct contains:
  - `auto_vec<const char *> candidates_array`
  - `Candidates *next` for freelist chaining
- Static module state:
  - `freeList` caches dead `Candidates` objects for reuse
- Internal helpers:
  - `Push`
  - `KillCandidates`
  - `FindClosestCharStar`

## Control flow
- `m2spellcheck_InitCandidates` either allocates a new `Candidates` via `xmalloc` or reuses one from `freeList`, then placement-news a fresh `auto_vec`.
- `m2spellcheck_Push` casts the opaque pointer and appends a candidate string with `safe_push`.
- `m2spellcheck_FindClosestCharStar` delegates to GCC’s `find_closest_string`.
- `m2spellcheck_KillCandidates` explicitly destroys the vector, links the container onto `freeList`, and nulls the caller’s pointer.

## Dependencies
- Uses GCC memory and container facilities from `gcc-consolidation.h`, notably `xmalloc`, `auto_vec`, and `find_closest_string`.
- Includes several gm2 headers, but the implementation itself directly relies only on the spellcheck header and GCC support types.

## Integration points
- Provides the backend suggestion mechanism for typo diagnostics in the Modula-2 frontend.
- The opaque `void *` API aligns with the matching `.def` module and allows Modula-2 code to treat candidate lists as foreign handles.

## Risks
- Candidate strings are stored as raw `const char *`; lifetime must outlive lookup.
- The freelist is module-global and unsynchronized, so the design assumes single-threaded frontend use.
- Explicit destructor management around placement new is correct but brittle if the struct layout changes.

## Test/build signals
- Build signal is successful use of GCC’s `auto_vec` and `find_closest_string` APIs.
- Runtime signal is deterministic nearest-string lookup and pointer nulling after `KillCandidates`.
