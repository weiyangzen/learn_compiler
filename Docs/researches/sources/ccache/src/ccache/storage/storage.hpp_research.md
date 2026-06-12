# Research: sources/ccache/src/ccache/storage/storage.hpp

## Purpose
Declares the top-level `storage::Storage` facade that exposes unified local and remote cache operations.

## Important APIs/data structures
Defines `k_redacted_secret`, forward declarations for remote storage bookkeeping structs, `get_features`, `get_redacted_url_str_for_logging`, and class `Storage` with public methods `finalize`, `get`, `put`, `remove`, `stop_remote_storage_helpers`, and `get_remote_storage_config_for_logging`. It embeds `local::LocalStorage local`.

## Control flow
The interface shows a simple public lifecycle with hidden lazy remote initialization. Private methods split responsibilities into backend initialization, backend failure handling, shard/backend selection, and remote get/put/remove flows.

## Dependencies
Depends on local storage, remote storage abstractions, digest types, `Overwrite`, and byte-oriented receiver callbacks.

## Integration points
This header is the storage entry point for higher layers in ccache. External code can use the embedded `local` member for local-only maintenance operations while using the facade for unified cache behavior.

## Risks
Because `local` is publicly embedded while remote orchestration is private, callers can bypass the facade for some operations and must understand the lifecycle implications. The class also owns opaque remote backend state, so copy semantics are intentionally absent.

## Test/build signals
The header is compact and policy-heavy, implying most behavior validation occurs in implementation-level integration tests rather than header-level unit tests.
