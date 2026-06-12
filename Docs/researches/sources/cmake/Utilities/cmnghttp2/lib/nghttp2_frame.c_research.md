# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_frame.c

## Purpose
This file implements serialization, deserialization, initialization, and helper utilities for nghttp2’s internal HTTP/2 frame representations. It covers core frames such as HEADERS, PRIORITY, SETTINGS, PUSH_PROMISE, PING, GOAWAY, and WINDOW_UPDATE, plus extension payloads for ALTSVC, ORIGIN, and PRIORITY_UPDATE.

## Important APIs/Data Structures
- Frame header helpers: `nghttp2_frame_pack_frame_hd`, `nghttp2_frame_unpack_frame_hd`, `nghttp2_frame_hd_init`.
- Frame lifecycle initializers/frees for `nghttp2_headers`, `nghttp2_priority`, `nghttp2_settings`, `nghttp2_push_promise`, `nghttp2_goaway`, `nghttp2_extension`, and related frame structs.
- Header-block packers: `nghttp2_frame_pack_headers`, `nghttp2_frame_pack_push_promise`, and private `frame_pack_headers_shared`.
- HPACK integration point: both header-block packers call `nghttp2_hd_deflate_hd_bufs`.
- Payload utilities: priority spec pack/unpack, settings payload pack/unpack, GOAWAY/ALTSVC/ORIGIN/PRIORITY_UPDATE unpackers, and padding helper `nghttp2_frame_add_pad`.
- Name/value helpers: `nghttp2_nv_array_copy`, `nghttp2_nv_array_sort`, `nghttp2_nv_equal`, and `nghttp2_iv_check`.

## Control Flow
Initialization functions stamp frame headers and attach owned payload pointers. Serialization functions assume the caller already reset an `nghttp2_bufs` sink and often reserve header space by shifting `buf->pos` before writing payload bytes. HEADERS and PUSH_PROMISE take a two-phase path: reserve the non-HPACK prefix, deflate header fields through `nghttp2_hd_deflate_hd_bufs`, then call `frame_pack_headers_shared`, which emits the first frame header and any needed CONTINUATION headers while adjusting `END_HEADERS`. Simpler frames write a fixed header and then copy or append typed payload fields. Parsing helpers are mostly direct field extraction from wire-format payloads, except ORIGIN unpacking, which scans once to count entries and total storage, allocates one block, then rescans to materialize null-terminated origins. Padding is applied after serialization by physically shifting the stored frame header one byte left, setting `PADDED`, fixing length, inserting pad length, and zero-filling trailing padding.

## Dependencies
- `nghttp2_frame.h` for declarations and type definitions.
- Internal helpers from `nghttp2_helper.h`, `nghttp2_net.h`, and `nghttp2_priority_spec.h`.
- `nghttp2_debug.h` for trace logging.
- Standard C headers for `memcpy`, `memmove`, `qsort`, `assert`, `errno`, and `stdio`.
- `nghttp2_hd.h` transitively through the frame header for HPACK deflation.

## Integration Points
- HPACK compression is delegated to `nghttp2_hd.c`.
- Buffer management is delegated to `nghttp2_buf.h` APIs and direct `nghttp2_buf` pointer manipulation.
- Session code elsewhere will use these routines to convert between structured frames and wire bytes.
- Extension frame support here aligns with public nghttp2 extension payload structs stored via `nghttp2_extension.payload`.

## Risks
- Many packers rely on caller-established buffer layout and enough reserved prefix capacity; misuse would corrupt output rather than fail gracefully.
- Several functions use `assert` instead of recoverable checks, especially for fixed-size writes and buffer assumptions in extension packers.
- Ownership conventions differ across frame types: some unpackers borrow payload buffers, while others allocate and transfer ownership. That increases free-path complexity.
- `nghttp2_frame_unpack_altsvc_payload2` returns `NGHTTP2_FRAME_SIZE_ERROR` without the `ERR_` prefix used elsewhere, which looks intentional in code but is a maintenance sharp edge.
- Padding logic mutates already-serialized buffers with `memmove`, so incorrect assumptions about layout would be hard to debug.

## Test/Build Signals
- Comments note several helpers exist only for unit tests, such as `nghttp2_frame_unpack_goaway_payload2` and `nghttp2_frame_unpack_altsvc_payload2`, indicating this file has direct test-facing seams.
- `nghttp2_iv_check` encodes protocol bounds for settings values, providing a clear target for negative tests.
- Debug traces around header continuation and padding suggest existing tests likely inspect multi-frame header serialization behavior.
