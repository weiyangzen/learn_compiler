# Research: sources/cmake/Utilities/cmlibuv/src/uv-common.c

## Purpose
Provides cross-platform libuv helpers shared by Unix and Windows backends: allocator indirection, error strings, IP address parsing/formatting, public wrapper APIs that validate and dispatch to backend internals, loop lifetime helpers, handle walking/debug printing, filesystem result cleanup, and loop metrics utilities.

## Important APIs/data structures
- Allocator layer: `uv_replace_allocator`, `uv__malloc`, `uv__calloc`, `uv__realloc`, `uv__reallocf`, `uv__free`, `uv__strdup`, `uv__strndup`, backed by `uv__allocator_t`.
- Error/name helpers: `uv_err_name`, `uv_err_name_r`, `uv_strerror`, `uv_strerror_r`, `uv__unknown_err_code`.
- Address helpers: `uv_ip4_addr`, `uv_ip6_addr`, `uv_ip4_name`, `uv_ip6_name`, `uv_ip_name`.
- Public wrappers over backend implementations: `uv_tcp_bind`, `uv_tcp_connect`, `uv_udp_init_ex`, `uv_udp_bind`, `uv_udp_connect`, `uv_udp_send`, `uv_udp_try_send`, `uv_udp_try_send2`, `uv_udp_recv_start`, `uv_udp_recv_stop`, `uv_read_start`, `uv_loop_configure`.
- Loop/handle utilities: `uv_default_loop`, `uv_loop_new`, `uv_loop_close`, `uv_loop_delete`, `uv_walk`, `uv_print_all_handles`, `uv_print_active_handles`, `uv_ref`, `uv_unref`, `uv_has_ref`, `uv_stop`, `uv_now`.
- FS cleanup and metrics: `uv__fs_scandir_cleanup`, `uv_fs_scandir_next`, `uv__fs_readdir_cleanup`, `uv__fs_get_dirent_type`, `uv_metrics_info`, `uv_metrics_idle_time`, `uv__metrics_update_idle_time`, `uv__metrics_set_provider_entry_time`.

## Control flow
The top of the file establishes a replaceable allocator table. All internal memory helpers route through that table, and `uv__free` preserves `errno` across custom free functions to match libuv assumptions.

Network-facing wrappers validate handle type, closing state, address family, queue preconditions, and whether a UDP handle is already connected before delegating to backend hooks such as `uv__tcp_bind`, `uv__tcp_connect`, `uv__udp_init_ex`, `uv__udp_bind`, `uv__udp_send`, and `uv__udp_recv_start`. This layer centralizes user-visible parameter checking and keeps platform backends focused on syscalls.

Loop helpers manage a singleton default loop and heap-allocated loops. `uv_loop_close` refuses to close if there are active requests or non-internal handles, then calls the platform-specific `uv__loop_close`. In debug builds it poisons the struct after close except for `data`, making post-close misuse easier to detect.

Filesystem cleanup helpers understand platform-specific `uv_fs_t` layouts, freeing scandir entries incrementally and converting backend dirent types into public `uv_dirent_type_t` values. Metrics helpers use `internal_fields` locks and timestamps to track idle-provider time when the loop was configured for that feature.

## Dependencies
- Shared headers: `uv.h`, `uv-common.h`.
- Standard C/POSIX headers for memory, strings, sockets, and interface names.
- Backend hooks declared in `uv-common.h`: `uv__udp_*`, `uv__tcp_*`, `uv__loop_configure`, `uv__socket_sockopt`, timer/process/threadpool cleanup functions.
- Public type definitions from `uv.h`, including `uv_loop_t`, `uv_handle_t`, `uv_fs_t`, and metrics structs.

## Integration points
- This is the main bridge between the libuv public API and backend-specific implementations in Unix and Windows files.
- Loop lifecycle helpers depend on platform-specific `uv_loop_init` and `uv__loop_close`.
- Shutdown via `uv_library_shutdown` coordinates process-title, signal, threadpool, and z/OS cleanup.
- The allocator replacement mechanism affects every backend file that uses `uv__malloc`/`uv__free`.

## Risks
- Memory ownership rules differ across OSes; `uv__fs_scandir_cleanup` explicitly switches between `free` and `uv__free`, so allocator mismatches are a maintenance risk.
- Public wrappers rely on backend-specific contracts staying aligned with common-layer validation. Divergence can create inconsistent behavior across platforms.
- `uv_default_loop` is a singleton with mutable global state; tests that assume isolation need careful teardown.
- Returning dynamically allocated strings from `uv_err_name`/`uv_strerror` for unknown codes is unusual and depends on callers eventually not leaking those fallback allocations if they retain the pointer.

## Test/build signals
- Several sections are gated by `!defined(CMAKE_BOOTSTRAP) || defined(_WIN32)`, so bootstrap/non-bootstrap builds do not expose the same surface area.
- There is explicit `_WIN32` branching in `uv__get_nbufs`, scandir cleanup, and IPv6 scope parsing, indicating cross-platform behavioral tests should cover both layouts.
- Destructor-based `uv_library_shutdown` is compiled only for GCC-like non-Windows targets, so shutdown coverage differs substantially by toolchain and OS.
