# Research: sources/coccinelle/bundles/parmap/parmap/src/parmap.mli

## Purpose
Defines Parmap's public API for process-based parallel map, fold, iteration, and specialized float-array operations on lists and arrays.

## Important APIs/Data Structures
- Global configuration: `set_default_ncores`, `get_default_ncores`, `get_ncores`, pinning toggles, `set_core_mapping`, `get_rank`.
- Input wrapper `type 'a sequence = L of 'a list | A of 'a array`.
- Core combinators: `parmapfold`, `parfold`, `parmap`, `pariter`, indexed variants, `array_parmap`, `array_parmapi`.
- Float specialization: `type buf`, `init_shared_buffer`, `array_float_parmap`, `array_float_parmapi`.
- Diagnostics: `debugging`, `redirect`, plus `WrongArraySize`.

## Control Flow
The API is designed around forking workers, optional per-worker initialization/finalization hooks, and either even partitioning or chunked on-demand scheduling. Generic sequence operations return lists, while array-specific and float-specialized paths preserve array structure.

## Dependencies
The interface relies on OCaml arrays/lists and the implementation's process management, shared buffer, and core-affinity support. Comments also reference `Unix`-like behavior for redirection and forking semantics.

## Integration Points
This is the central contract consumed by examples, tests, and upstream users. The specialized float-array API integrates with internal bytearray/shared-buffer infrastructure to avoid generic marshaling overhead.

## Risks
Correctness of folds depends on associative/commutative operators because evaluation order changes in parallel. Users must also understand ordering flags, chunk size tradeoffs, and environment-sensitive core pinning behavior.

## Test/Build Signals
The extensive `tests/` programs exercise empty inputs, ordering, chunksize behavior, float specialization, scalability, and exception handling. Interface/implementation signature matching is the build-time contract.
