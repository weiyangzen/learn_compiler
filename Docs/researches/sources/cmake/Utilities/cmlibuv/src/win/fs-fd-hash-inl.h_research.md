# Research: sources/cmake/Utilities/cmlibuv/src/win/fs-fd-hash-inl.h

## Purpose
Defines an internal hash table used by the Windows filesystem backend to track extra metadata for file descriptors opened with file-mapping support.

## Important APIs/data structures
- `struct uv__fd_info_s`: stores per-fd metadata such as `flags`, `is_directory`, `mapping`, `size`, and `current_pos`.
- Hash storage: `uv__fd_hash_entry_s`, `uv__fd_hash_entry_group_s`, `uv__fd_hash_bucket_s`.
- Operations: `uv__fd_hash_init`, `uv__fd_hash_get`, `uv__fd_hash_add`, `uv__fd_hash_remove`.
- Static storage: `uv__fd_hash_mutex`, one initial group per bucket in `uv__fd_hash_entry_initial`, and the bucket array `uv__fd_hash`.

## Control flow
Initialization creates the mutex and points every bucket at its statically allocated first group. Lookups hash on `fd % UV__FD_HASH_SIZE`, then scan the first partially filled group followed by linked overflow groups until a matching descriptor is found. Inserts first search for an existing entry; if absent, they append into the head group and allocate a new head group whenever the bucket size crosses a multiple of `UV__FD_HASH_GROUP_SIZE`. Removes copy out the stored info, decrement bucket size, and compact by moving the current head’s last active entry into the removed slot. If a whole overflow group becomes unused, it is freed.

## Dependencies
- Includes `uv.h` and `internal.h`.
- Uses `uv_mutex_t`, `uv_mutex_init/lock/unlock`, `uv__malloc`, `uv__free`, and `uv_fatal_error`.
- Intended for inclusion into Windows filesystem implementation files rather than separate compilation.

## Integration points
- Supports Windows FS operations that need to remember mapping state for `UV_FS_O_FILEMAP` descriptors.
- Shares libuv allocator and fatal-error conventions with the rest of the Windows backend.

## Risks
- This is header-inlined mutable global state; including it in multiple translation units with separate expectations would be problematic, so it must be used exactly as intended by the backend.
- The compaction strategy overwrites removed slots with the newest head-group entry, which is efficient but means entry order is unstable.
- Mutex initialization failure is treated as fatal, reflecting that higher layers do not expect recovery from hash-subsystem setup failures.

## Test/build signals
- Since the file is an inline implementation, compiler warnings or ODR-like misuse would surface during backend compilation rather than linkage.
- Useful tests would focus on collisions, growth past the first group, removal compaction, and mapped-empty-file behavior (`mapping == INVALID_HANDLE_VALUE`).
