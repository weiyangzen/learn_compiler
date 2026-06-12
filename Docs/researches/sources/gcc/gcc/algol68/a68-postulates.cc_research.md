# Research: sources/gcc/gcc/algol68/a68-postulates.cc

## Purpose
This file manages lightweight linked lists of mode-equivalence postulates used by the moid/equivalence machinery. It provides initialization, recycling, insertion, and lookup operations for `POSTULATE_T` records.

## Important APIs/data structures
- `a68_init_postulates()`: clears both active and free-list heads in global state.
- `a68_free_postulate_list(POSTULATE_T *start, POSTULATE_T *stop)`: returns a list segment to the reusable free list.
- `a68_make_postulate(POSTULATE_T **p, MOID_T *a, MOID_T *b)`: allocates or reuses a `POSTULATE_T`, initializes pair fields, and pushes it to the front of a list.
- `a68_is_postulated_pair` and `a68_is_postulated`: linear membership checks over a list.
- The only local data structure is `POSTULATE_T`, which stores two `MOID_T *` values and a `next` pointer.

## Control flow
- Initialization sets `A68(top_postulate)` and `A68(top_postulate_list)` to `NO_POSTULATE`.
- `a68_make_postulate` prefers reusing nodes from `A68(top_postulate_list)`; otherwise it allocates through GCC GC and increments the global creation counter.
- `a68_free_postulate_list` finds the last node before `stop` and splices the released segment onto the global free list.
- Lookup helpers perform simple linear scans comparing pointer identity on `MOID_T` values.

## Dependencies
- Includes `a68.h` for `POSTULATE_T`, `MOID_T`, global state macros, and `ggc_cleared_alloc`.
- Does not depend on parser tree state directly; this is a small support unit for mode reasoning.

## Integration points
- `a68_parser` calls `a68_init_postulates` during global parse initialization.
- The moid-equivalence code can use these postulate lists to avoid infinite recursion or to memoize assumptions during equivalence checks.
- Because allocation is GGC-backed and recycled through a manual free list, the file sits at the boundary between front-end semantic logic and GCC memory-management conventions.

## Risks
- The free-list API assumes `start` and `stop` delimit a valid contiguous sublist; misuse would corrupt the list structure.
- Lookups use pointer identity, so callers must intern/reuse `MOID_T` objects consistently.
- The code is intentionally minimal and contains no defensive assertions, which makes silent list corruption harder to diagnose.

## Test/build signals
- The exported APIs are declared in `a68.h` and used during parser startup and moid processing, so build breakage would be immediate if signatures drift.
- No direct tests are present. Relevant signals are correct termination of recursive mode-equivalence checks and absence of runaway `POSTULATE_T` allocation under repeated semantic analysis.
