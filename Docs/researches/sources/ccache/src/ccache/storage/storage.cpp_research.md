# Research: sources/ccache/src/ccache/storage/storage.cpp

## Purpose
Implements the top-level storage orchestrator that combines local cache access with one or more configured remote backends.

## Important APIs/data structures
Important structures are `RemoteStorageShardConfig`, `RemoteStorageConfig`, `RemoteStorageBackendEntry`, and `RemoteStorageEntry`. Key functions are `get_features`, `parse_storage_config`, `parse_storage_configs`, `find_remote_storage_helper`, `get_remote_storage`, `get_redacted_url_str_for_logging`, `get_shard_url`, and all `storage::Storage` methods.

## Control flow
Startup path `init_remote_storage()` parses the `remote_storage` config string, resolves helper search paths, selects builtin or helper-backed implementations by scheme, and stores lazy backend entries. `get()` tries local storage first unless `remote_only` is set, optionally resharing local hits to remote storage, then falls back to `get_from_remote_storage()` which selects a shard, lazily constructs the backend, measures latency, records hit/miss/error statistics, and repopulates local storage on remote hits. `put()` writes locally unless remote-only and then attempts remote writes for self-contained entries only. `remove()` mirrors deletion locally and remotely. Backend selection uses weighted rendezvous hashing via `get_shard_url`, and failures permanently mark a backend entry as failed for the life of the `Storage` object.

## Dependencies
Depends on configuration, local storage, all enabled remote backends, helper selection, URL parsing, environment PATH lookup, timing, hashing, and cache-entry header inspection.

## Integration points
This is the central bridge between ccache command execution and all storage implementations. It owns redacted logging output for remote URLs, helper discovery policy, sharding semantics, and remote-statistic increments recorded through `LocalStorage`.

## Risks
The config grammar is parsed manually, so backward-compatibility aliases and attribute forwarding are easy places for regression. Marking a backend as failed is sticky within a process, which is pragmatic but can hide transient backend recovery. Shard choice depends on digest stability and exact rendezvous-hash math, so changes there would remap remote cache populations.

## Test/build signals
The file includes both builtin and helper-backed paths, so end-to-end remote-storage tests are the main correctness signal. Feature strings and redacted logging helpers indicate this code also supports user-visible capability reporting and diagnostics.
