# Research: sources/babeltrace/src/fd-cache/fd-cache.hpp

Source group: `group-000022-7a6b2b5baa8b`
Grouped report: `Docs/researches/groups/group-000022-7a6b2b5baa8b_research.md`

## `sources/babeltrace/src/fd-cache/fd-cache.hpp`
- Purpose: declares the cache and handle structs plus the small public API.
- Important symbols: `struct bt_fd_cache_handle`, `struct bt_fd_cache`, `bt_fd_cache_handle_get_fd()`, `bt_fd_cache_init/fini/get_handle/put_handle`.
- Dependencies: GLib.
- Integration role: lightweight interface consumed by readers needing cached readonly FDs without exposing the internal refcount/key bookkeeping.
- Risks: the public handle is just a raw `fd` wrapper; users must return it with `bt_fd_cache_put_handle()` rather than treating it as a persistent FD owner.
- Study notes: the header intentionally hides internal lifetime fields, so the C++ file is required to understand refcount semantics.
