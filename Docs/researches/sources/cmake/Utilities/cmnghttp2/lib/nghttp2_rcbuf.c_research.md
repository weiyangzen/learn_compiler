# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_rcbuf.c

## Purpose
This file implements a small reference-counted buffer object used by nghttp2 to share byte storage, optionally with a trailing NUL terminator for string-like uses.

## Important APIs/Data Structures
- Constructors: `nghttp2_rcbuf_new`, `nghttp2_rcbuf_new2`.
- Lifetime helpers: `nghttp2_rcbuf_del`, `nghttp2_rcbuf_incref`, `nghttp2_rcbuf_decref`.
- Accessors: `nghttp2_rcbuf_get_buf`, `nghttp2_rcbuf_is_static`.
- Uses `nghttp2_rcbuf` fields `mem_user_data`, `free`, `base`, `len`, and `ref`.

## Control Flow
- `nghttp2_rcbuf_new` performs one contiguous allocation for both the metadata struct and payload bytes, stores the allocator's free callback and user data, points `base` just past the struct header, sets `len`, and initializes `ref` to `1`.
- `nghttp2_rcbuf_new2` builds on `new`, allocates one extra byte, then copies source bytes and writes a NUL terminator while keeping logical `len` equal to `srclen`.
- `nghttp2_rcbuf_del` frees the whole allocation using only the stored free callback and user data.
- `incref` and `decref` treat `ref == -1` as a static/non-owning sentinel:
  - static buffers ignore refcount changes,
  - dynamic buffers assert positive refcounts and free on transition to zero.
- `get_buf` returns an `nghttp2_vec` view over `base` and `len`.

## Dependencies
- Includes `nghttp2_rcbuf.h`, standard headers, `nghttp2_mem.h`, and `nghttp2_helper.h`.
- Uses allocator wrappers from `nghttp2_mem` and copy helper `nghttp2_cpymem`.

## Integration Points
- Header and string storage code can use `nghttp2_rcbuf_new2` when both explicit length and accidental C-string compatibility are useful.
- The stored free callback allows buffers to outlive direct access to the original `nghttp2_mem` object.
- `nghttp2_vec` return values make it easy to pass the buffer into APIs expecting base/length pairs.

## Risks
- The static-buffer sentinel `ref == -1` is a compact convention but easy to misuse if callers fabricate or modify buffers manually.
- `nghttp2_rcbuf_del` bypasses reference counting entirely, so callers must reserve it for unconditional destruction paths.
- The implementation assumes the allocator used for creation remains compatible with the stored free callback through the buffer's lifetime.

## Test/Build Signals
- Build validation covers allocator and vector type compatibility.
- Good runtime tests include contiguous-allocation layout, NUL-terminated constructor behavior, reference-count transitions, static-buffer behavior, and double-decref protection via assertions.
