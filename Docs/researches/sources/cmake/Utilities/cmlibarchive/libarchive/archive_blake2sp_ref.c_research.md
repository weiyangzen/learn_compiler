# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_blake2sp_ref.c

## Purpose
`archive_blake2sp_ref.c` implements the parallel BLAKE2sp variant on top of the sequential BLAKE2s engine. It distributes input across eight leaf states, then hashes the leaf digests with a root state.

## Important APIs/Data Structures
- Parallelism constant: `PARALLELISM_DEGREE 8`.
- Internal initializers:
  `blake2sp_init_leaf_param()`, `blake2sp_init_leaf()`, `blake2sp_init_root()`.
- Public APIs:
  `blake2sp_init()`, `blake2sp_init_key()`, `blake2sp_update()`, `blake2sp_final()`, `blake2sp()`.
- State structure from header: `blake2sp_state`, containing eight leaf `blake2s_state` instances, one root state, staging buffer, and output length.

## Control Flow
- Initialization sets up a tree-hash parameter block for the root and each leaf; the last leaf and root are marked as `last_node`.
- Keyed initialization injects a shared padded key block into every leaf and wipes the temporary block.
- `blake2sp_update()` first fills any partial staging buffer, then processes striped input where leaf `i` consumes every eighth BLAKE2s block. This happens either in a plain loop or under OpenMP parallel sections.
- `blake2sp_final()` flushes buffered per-leaf tails, finalizes all leaves into eight 32-byte digests, feeds those digests into the root state, and finalizes the root digest.
- `blake2sp()` is the one-shot form performing the same tree-hash pattern with local leaf/root contexts.

## Dependencies
- Includes `archive_platform.h`, `archive_blake2.h`, `archive_blake2_impl.h`.
- Relies directly on the sequential `blake2s_*` functions declared in the header and implemented in `archive_blake2s_ref.c`.
- Optionally includes `<omp.h>` and uses `_OPENMP` pragmas for parallel leaf processing.

## Integration Points
- Implements the `blake2sp_*` API declared in `archive_blake2.h`.
- Serves as a higher-throughput hashing option for consumers that want BLAKE2 family functionality without external crypto libraries.

## Risks
- Tree hashing is more stateful than sequential hashing: incorrect leaf offsets, root `inner_length`, or last-node handling would produce invalid digests.
- OpenMP builds must preserve deterministic behavior between threaded and non-threaded paths.
- The striped input distribution means callers cannot intermix this context with sequential BLAKE2s expectations.

## Test/Build Signals
- `_OPENMP` guards signal an optional parallel build optimization rather than a hard dependency.
- `BLAKE2SP_SELFTEST` builds a standalone known-answer test harness using `blake2-kat.h`.
- Temporary key material is zeroed after keyed initialization, matching the security posture of the sequential implementation.
