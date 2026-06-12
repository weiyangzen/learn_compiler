# Research: sources/ccache/src/ccache/storage/remote/redisstorage.hpp

## Purpose
Declares the builtin Redis remote storage implementation.

## Important APIs/data structures
The public type is `storage::remote::RedisStorage`, another `RemoteStorage` subclass exposing only `create_backend`.

## Control flow
Like the other backend headers, this file represents a factory seam rather than operational logic. Concrete connection setup is deferred to the backend implementation.

## Dependencies
Depends on `remotestorage.hpp`, `cxxurl::Url`, and standard smart-pointer/vector types.

## Integration points
Included conditionally by `storage.cpp` when Redis support is compiled in. The scheme map binds both `redis` and `redis+unix` to this implementation.

## Risks
The narrow interface keeps compile-time coupling low, but all runtime behavior depends on URL conventions and hiredis-backed implementation details.

## Test/build signals
Feature-gated inclusion is the main build signal here. Functional validation is deferred to backend construction and operation tests.
