# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_rcbuf.h

## Purpose
This header defines the internal layout and constructor/destructor interface for nghttp2's reference-counted buffer type.

## Important APIs/Data Structures
- `struct nghttp2_rcbuf` stores:
  - allocator user data and free callback,
  - payload base pointer,
  - payload length,
  - reference count.
- Declares:
  - `nghttp2_rcbuf_new`
  - `nghttp2_rcbuf_new2`
  - `nghttp2_rcbuf_del`

## Control Flow
- The header itself contains no runtime behavior, but its field comments show the ownership model:
  - allocator information is captured at creation time,
  - `len` is logical payload length,
  - refcount governs shared ownership in the implementation.

## Dependencies
- Includes public `nghttp2/nghttp2.h`.
- Constructor declarations depend on `nghttp2_mem` being visible transitively through public headers or prior includes in users.

## Integration Points
- Internal code that needs refcounted binary or string storage can include this header and use the constructors implemented in `nghttp2_rcbuf.c`.
- The explicit struct definition allows close-to-the-metal code to inspect buffer length and base directly.

## Risks
- Because only the constructors/destructor are declared here, users also need the `.c`-local helper declarations from other headers or forward declarations if they want `incref`/`decref` style APIs.
- Exposing the struct increases the chance that callers manipulate `ref` directly and violate ownership rules.
- The header’s reliance on transitive visibility of `nghttp2_mem` can make include-order mistakes harder to diagnose.

## Test/Build Signals
- Compilation will catch type-visibility regressions around `nghttp2_mem` and `nghttp2_rcbuf`.
- Runtime assurance depends on the implementation tests for allocation and refcount behavior.
