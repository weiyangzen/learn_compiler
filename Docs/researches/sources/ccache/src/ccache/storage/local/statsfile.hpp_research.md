# Research: sources/ccache/src/ccache/storage/local/statsfile.hpp

## Purpose
Declares the lightweight wrapper around a single local-cache statistics file.

## Important APIs/data structures
The main type is `storage::local::StatsFile`, with the `OnlyIfChanged` enum controlling write suppression. Public methods are the constructor, `read()`, and `update()`.

## Control flow
The API shape makes read-only access lock-free and pushes serialized mutation through `update(std::function<...>)`. Callers supply the mutation logic, while the implementation owns locking and persistence.

## Dependencies
Uses `core::StatisticsCounters`, `std::filesystem::path`, and standard functional/optional types.

## Integration points
This header is the storage-accounting seam between cache-directory code and counter persistence. `LocalStorage` and any stats-related tooling depend on its stable contract.

## Risks
Because callers mutate counters via callbacks, invariants are distributed across call sites rather than centralized in this class. The simple interface also means schema changes in `StatisticsCounters` have to stay compatible with all existing persisted files.

## Test/build signals
The narrow API indicates a reusable primitive meant for many integration paths. The presence of `OnlyIfChanged` shows disk churn and lock contention are part of the expected runtime profile.
