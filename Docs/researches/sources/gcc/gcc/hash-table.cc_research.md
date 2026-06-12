# Research: sources/gcc/gcc/hash-table.cc

## Purpose
Supplies non-template support code for the generic `hash_table` implementation: the prime/inverse table used for probing, size selection, mem-stats descriptor initialization, statistics dumping, and the checking failure handler.

## Important APIs/data structures
- `prime_tab[]`: table of probe sizes and multiplicative inverses.
- `hash_table_sanitize_eq_limit`: limits work done by `hash_table::verify`.
- `hash_table_higher_prime_index(unsigned long)`: binary-searches `prime_tab` for the first sufficiently large size.
- `hash_table_usage()`: lazily returns the global mem-stats descriptor for hash tables.
- `dump_hash_table_loc_statistics()`: dumps per-origin allocation statistics.
- `hashtab_chk_error()`: emits a consistency failure and terminates via `gcc_unreachable()`.

## Control flow
The prime-index function performs a binary search over `prime_tab` and asserts if the request exceeds the supported maximum size. `hash_table_usage` uses function-local static initialization to avoid global-order problems. `dump_hash_table_loc_statistics` iterates from `HASH_TABLE_ORIGIN` through `HASH_SET_ORIGIN` when statistics gathering is enabled.

## Dependencies
- Includes `hash-table.h` and therefore mem-stats infrastructure.
- Uses GCC config/system/coretypes headers, `ARRAY_SIZE`, `gcc_assert`, and `gcc_unreachable`.

## Integration points
- All `hash_table`, `hash_map`, and `hash_set` instances rely on `prime_tab` sizing and `hash_table_higher_prime_index`.
- Checking builds use `hashtab_chk_error` when a descriptor's hash and equality contract is violated.
- Mem-stats reporting hooks into GCC's global allocation tracking.

## Risks
- `prime_tab` is finite; pathological or corrupted size requests abort.
- Performance and collision behavior depend heavily on this table and the chosen modulus strategy.
- The checking error message assumes the only sanitizer failure mode is "equal but different hash", which is accurate for current verification but narrow.

## Test/build signals
- No direct selftests here.
- Runtime coverage comes indirectly from all users of `hash_table`, plus checking builds that enable sanitization and mem-stat builds that call the statistics functions.
