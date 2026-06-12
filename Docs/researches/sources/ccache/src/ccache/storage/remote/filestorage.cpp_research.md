# Research: sources/ccache/src/ccache/storage/remote/filestorage.cpp

## Purpose
Implements the builtin remote storage backend that maps remote-cache entries onto a filesystem directory tree addressed by `file:` URLs.

## Important APIs/data structures
Defines an internal `FileStorageBackend : RemoteStorage::Backend` with `get`, `put`, `remove`, and `get_entry_path`. Important configuration data are `Layout` (`flat` or `subdirs`), optional `umask`, and `update-mtime`.

## Control flow
The constructor validates and normalizes the `file:` URL, then parses attributes such as layout, umask, and mtime updating. `get()` derives a path from the digest, returns `nullopt` on missing files, optionally touches mtimes for external LRU policies, and reads file contents into `util::Bytes`. `put()` optionally short-circuits on preexisting entries when overwrite is disabled, creates parent directories, ensures a cache tag, and writes atomically via `core::AtomicFile`. `remove()` delegates to `util::remove_nfs_safe`.

## Dependencies
Depends on filesystem utilities, `DirEntry`, atomic file creation, umask scoping, and base16 digest formatting. It also uses the common `RemoteStorage::Backend` failure model.

## Integration points
`storage.cpp` exposes this backend as the always-available builtin implementation for the `file` scheme. The path layout must remain compatible with any external tooling that inspects or prunes remote file caches.

## Risks
Behavior differs by platform because Windows accepts UNC-style hosts while POSIX rejects non-local hosts. Unknown attributes are only logged, so misconfiguration can degrade behavior silently. Since this is not content-addressed by directory metadata, external mutation of the backing directory can race with ccache operations.

## Test/build signals
As the default builtin remote backend, this path is likely covered by remote-storage integration tests even when HTTP/Redis are disabled. The use of atomic writes and `remove_nfs_safe` signals expected deployment on shared or flaky filesystems.
