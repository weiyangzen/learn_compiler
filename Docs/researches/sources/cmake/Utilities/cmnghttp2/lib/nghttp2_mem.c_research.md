# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_mem.c

## Purpose
This file adapts the public `nghttp2_mem` allocator interface into concrete wrapper functions and provides the default allocator backed by libc `malloc`/`calloc`/`realloc`/`free`.

## Important APIs/Data Structures
- Static default callbacks: `default_malloc`, `default_free`, `default_calloc`, `default_realloc`.
- `static nghttp2_mem mem_default`: singleton allocator descriptor with `mem_user_data = NULL`.
- Public wrappers: `nghttp2_mem_default`, `nghttp2_mem_malloc`, `nghttp2_mem_free`, `nghttp2_mem_free2`, `nghttp2_mem_calloc`, `nghttp2_mem_realloc`.

## Control Flow
- The default callbacks ignore `mem_user_data` and forward directly to the corresponding libc allocator.
- `nghttp2_mem_default` returns the address of the static singleton.
- The wrapper APIs simply dispatch through the function pointers stored in the provided `nghttp2_mem` object, preserving custom allocator context.

## Dependencies
- Includes `nghttp2_mem.h`.
- Relies on the public `nghttp2_mem` struct shape defined in `nghttp2/nghttp2.h`.
- Uses standard allocation functions through transitive standard-library declarations from public headers.

## Integration Points
- Most internal containers and buffers in this subset accept an `nghttp2_mem *` and call these wrappers instead of raw libc allocation.
- `nghttp2_mem_free2` is specifically useful when an object stores only the raw `nghttp2_free` callback and its user-data, such as `nghttp2_rcbuf`.
- Applications can inject custom allocators at session setup time and have those choices propagate through these wrappers.

## Risks
- The wrapper layer assumes the passed `nghttp2_mem *` is valid and fully initialized; there are no null guards.
- Mixing allocators across allocate/free boundaries would be a serious ownership bug and is not defended against here.
- The singleton `mem_default` is process-global; it is safe because it is immutable after initialization.

## Test/Build Signals
- Build success confirms the `nghttp2_mem` struct still matches the initializer order used for `mem_default`.
- Runtime confidence comes from allocator-substitution tests and from any container/buffer tests that run under a custom `nghttp2_mem`.
