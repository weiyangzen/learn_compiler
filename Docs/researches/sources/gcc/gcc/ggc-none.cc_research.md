# Research: sources/gcc/gcc/ggc-none.cc

## Purpose

`ggc-none.cc` provides a null GC backend for GCC generator programs and select targets that do not need the real garbage collector. It replaces managed allocation with plain `xmalloc`/`xcalloc`/`xrealloc`/`free`, disables collection, and rejects finalizers.

## Important APIs/data structures

- `ggc_round_alloc_size`: identity function for requested size.
- Allocation entry points:
  - `ggc_internal_alloc`
  - `ggc_internal_alloc_no_dtor`
  - `ggc_internal_cleared_alloc`
  - `ggc_internal_cleared_alloc_no_dtor`
  Alias-based or wrapper-based forms are selected depending on `HAVE_ATTRIBUTE_ALIAS`.
- Utility functions:
  - `ggc_realloc_stat`
  - `ggc_free`
  - `ggc_grow`
  - `ggc_trim`

## Control flow

1. Allocation requests flow directly to `xmalloc` or `xcalloc`.
2. Each allocation asserts that the finalizer callback is null because this backend does not support destructors/finalizers.
3. `ggc_realloc_stat` forwards to `xrealloc`.
4. `ggc_free` forwards to `free`.
5. `ggc_grow` and `ggc_trim` are intentional no-ops because there is no collector state to tune or release.

## Dependencies

- `system.h` and GCC allocation helpers (`xmalloc`, `xcalloc`, `xrealloc`)
- `coretypes.h`
- `hash-table.h`
- Chooses `bconfig.h` for generator builds and `config.h` otherwise

## Integration points

- Used by `gen*` programs and configurations where the full collector would pull in unnecessary tree/runtime machinery.
- Must match the signatures expected by generic allocation wrappers in GCC headers/macros so clients can switch between real and null collectors transparently.

## Risks

- Because collection is absent, code paths that rely on reclamation semantics or finalizers cannot be exercised under this backend.
- The `gcc_assert (!f)` checks make destructor-bearing allocations a hard failure rather than a silent leak, which is appropriate but can surprise code accidentally reused from the full compiler.
- Behavior diverges sharply from `ggc-page.cc`, so bugs hidden by never-collecting execution can remain until tested under the real collector.

## Test/build signals

- This backend is primarily validated by successful execution of generator programs.
- The strongest built-in signal is the assertion rejecting finalizers.
- Since `ggc_grow` and `ggc_trim` do nothing, test coverage should come from clients that only need allocation compatibility, not GC semantics.
