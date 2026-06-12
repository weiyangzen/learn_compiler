# Research: sources/cmake/Utilities/cmlibuv/src/unix/os390-proctitle.c

## Purpose
Implements z/OS process-title support with a conservative in-memory strategy that tracks a copied argument block and a separate heap-allocated title string.

## Important APIs/Data Structures
- `uv_setup_args()` clones `argv` into one contiguous allocation and records it in `args_mem`.
- `uv_set_process_title()` and `uv_get_process_title()` synchronize access through `process_title_mutex` initialized via `uv_once`.
- Static globals `process_title`, `args_mem`, `process_title_mutex`, and `process_title_mutex_once` hold the subsystem state.

## Control Flow
- Setup computes the total byte size for copied argv strings plus pointer table, allocates one block, copies all strings, and seeds `process_title` from `argv[0]`.
- Setting the title requires prior successful setup, duplicates the new title, swaps it under a mutex, and intentionally leaves the active pointer alive beyond shutdown.
- Getting the title validates buffer sizing under the same mutex and copies the cached string if it fits.
- Cleanup only frees the argv-copy block for leak tooling hygiene and does not reclaim the current title string because the process may still expose it.

## Dependencies
- libuv synchronization and allocation helpers: `uv_mutex_init`, `uv_mutex_lock`, `uv_mutex_unlock`, `uv_once`, `uv__malloc`, `uv__free`, `uv__strdup`.
- Standard C string routines: `strlen`, `memcpy`, `strcpy`.

## Integration Points
- Serves the public `uv_setup_args()`, `uv_set_process_title()`, and `uv_get_process_title()` APIs on z/OS where the generic argv-overwrite logic is not used.
- Pairs with generic cleanup paths that call `uv__process_title_cleanup()` during teardown.

## Risks
- If `uv_setup_args()` is skipped or fails, both title getter and setter return `UV_ENOBUFS`, so failures are late and stateful.
- Cleanup does not free `process_title`, intentionally trading cleanliness for safety; repeated retitles can grow process-lifetime heap usage.
- The implementation updates only libuv's cached title, not any kernel-visible process table entry.

## Test/Build Signals
- The file is selected specifically for `__MVS__`/z/OS builds and avoids non-portable argv-overwrite assumptions present in the generic Unix implementation.
- Mutex/once usage shows intended thread-safe API behavior.
- No direct tests are embedded; useful validation signals are repeated set/get calls, failed pre-setup calls, and leak-check expectations around `args_mem`.
