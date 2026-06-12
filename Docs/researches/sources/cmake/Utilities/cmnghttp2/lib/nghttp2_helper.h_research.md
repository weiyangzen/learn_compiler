# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_helper.h

## Purpose
This header exposes small internal utility APIs and inline macros used broadly across nghttp2 for comparisons, buffer handling, flow-control bookkeeping, endian conversion, and HTTP field validation.

## Important APIs/Data Structures
- Inline max/min generators: `nghttp2_max_def` and `nghttp2_min_def` instantiate typed helpers such as `nghttp2_max_uint64` and `nghttp2_min_size`.
- `lstreq(A, B, N)`: literal string equality helper that checks both size and bytes.
- `nghttp2_struct_of(ptr, type, member)`: container-of macro for recovering enclosing structs from member pointers.
- Declares endian helpers, `nghttp2_downcase`, flow-control helpers, and `nghttp2_cpymem`.
- Declares validation routines for header names and values plus pseudo-header-specific value forms.

## Control Flow
- Most behavior is provided either by inline macros expanded at call sites or by the functions implemented in `nghttp2_helper.c`.
- The flow-control APIs are intentionally declared here because many session and stream modules need consistent local window arithmetic.

## Dependencies
- Includes `<string.h>`, `<stddef.h>`, public `nghttp2/nghttp2.h`, and internal allocator interface `nghttp2_mem.h`.
- Depends on standard integer and error definitions made available transitively by `nghttp2/nghttp2.h`.

## Integration Points
- `nghttp2_http.c`, `nghttp2_pq.c`, `nghttp2_ratelim.c`, `nghttp2_map.c`, and `nghttp2_rcbuf.c` all depend on symbols or macros declared here.
- The inline min/max helpers are part of the implementation style for avoiding repeated ad hoc comparisons in performance-sensitive code.
- The header forms part of the internal utility layer shared by parsers, containers, and transport accounting.

## Risks
- Macro-based helpers evaluate arguments directly, so callers should avoid expressions with side effects.
- `nghttp2_struct_of` depends on layout correctness; misuse can produce invalid pointer arithmetic.
- The header mixes general utilities with protocol-specific validation APIs, so changes can have wide rebuild and semantic impact.

## Test/Build Signals
- This header is heavily included, so signature or macro breakage should fail compilation quickly.
- Behavioral validation comes from the many modules that consume the corresponding `.c` implementation, especially HTTP validation and flow-control tests.
