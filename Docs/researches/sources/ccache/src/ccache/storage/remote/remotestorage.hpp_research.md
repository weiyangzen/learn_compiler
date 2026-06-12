# Research: sources/ccache/src/ccache/storage/remote/remotestorage.hpp

## Purpose
Defines the abstract interface and common types for all remote storage backends.

## Important APIs/data structures
Key items are the default timeout constants, `RemoteStorage`, nested `RemoteStorage::Backend`, `Backend::Attribute`, `Backend::Failure`, and `Backend::Failed`. Core virtual methods are `get`, `put`, `remove`, `stop`, and factory method `create_backend`.

## Control flow
The abstraction separates storage selection from storage use: a `RemoteStorage` implementation creates a backend instance lazily, and the backend instance performs actual operations. The inline `Failed` constructors and `failure()` accessor preserve whether a backend-construction problem was a timeout or a generic error.

## Dependencies
Depends on `Hash::Digest`, `storage::Overwrite`, `util::Bytes`, `cxxurl::Url`, and `tl::expected`.

## Integration points
All builtin and helper-backed remote implementations conform to this header. `storage.cpp` stores `shared_ptr<RemoteStorage>` factories and `unique_ptr<Backend>` instances using exactly this contract.

## Risks
This is a foundational interface: even small signature changes fan out across every remote backend and the storage orchestrator. The `Attribute` structure also serves as the generic config transport layer, so parser and backend must agree on naming and decoding.

## Test/build signals
The interface explicitly models timeout versus generic failure, which is a signal that higher-level retry/disable behavior depends on that distinction. The lazy backend-creation comment documents intended construction timing for tests and runtime.
