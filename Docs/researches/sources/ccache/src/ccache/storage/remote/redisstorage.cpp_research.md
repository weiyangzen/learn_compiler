# Research: sources/ccache/src/ccache/storage/remote/redisstorage.cpp

## Purpose
Implements the builtin Redis remote storage backend on top of hiredis.

## Important APIs/data structures
Defines `RedisStorageBackend : RemoteStorage::Backend`, the smart-pointer aliases `RedisContext` and `RedisReply`, timeout conversion helper `to_timeval`, credential parser `split_user_info`, and per-operation methods `get`, `put`, `remove`, `connect`, `select_database`, `authenticate`, `redis_command`, and `get_key_string`.

## Control flow
The constructor validates the URL, parses connect and operation timeouts, then connects, authenticates, and selects the database. `get()` issues `GET` and maps Redis string/nil replies into bytes or `nullopt`. `put()` optionally uses `EXISTS` when overwrite is disabled, then writes with `SET`. `remove()` uses `DEL`. `connect()` supports both TCP `redis:` and Unix-socket `redis+unix:` URLs, translates hiredis connection errors into `RemoteStorage::Backend::Failed`, and configures socket timeouts. `authenticate()` handles both password-only and username-plus-password URL forms. `select_database()` derives the DB number from the URL path or `db` query parameter.

## Dependencies
Depends on hiredis, `Hash::Digest`, generic timeout parsing, URL parsing, and string formatting/logging utilities.

## Integration points
This backend is registered by `storage.cpp` for `redis` and `redis+unix` when the feature is enabled. URL redaction in higher layers matters because this file logs AUTH commands and connection targets. Key naming uses a `ccache:` prefix, which is the storage namespace contract visible to external Redis inspection.

## Risks
Redis reply-type assumptions are strict, so server-side scripting or proxies returning unexpected types cause hard failures. Authentication and DB selection are URL-driven and easy to misconfigure. Timeout semantics depend on hiredis version support, especially for explicit timeout error codes.

## Test/build signals
The constructor performs eager connection setup, so backend-creation tests will catch connectivity and authentication issues immediately. Feature gating around hiredis means builds without Redis support should exclude this code cleanly.
