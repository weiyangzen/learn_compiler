# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_frame.h

## Purpose
This header defines nghttp2’s internal frame-layer constants and APIs for HTTP/2 wire encoding/decoding. It centralizes frame size limits, bit masks, extension payload unions, per-frame constructors/destructors, pack/unpack functions, and helper utilities for header lists and settings vectors.

## Important APIs/Data Structures
- Protocol constants: stream/window/settings masks, `NGHTTP2_FRAME_HDLEN`, frame size bounds, payload defaults, padding limits, and `NGHTTP2_FRAMEBUF_CHUNKLEN`.
- `nghttp2_ext_frame_payload`: union covering ALTSVC, ORIGIN, and PRIORITY_UPDATE extension payload structs.
- Serialization/deserialization declarations for every core frame and supported extension frame.
- Initialization/free APIs for frame structs, which encode ownership rules in comments.
- Helper APIs for name/value arrays and settings validation.
- `nghttp2_frame_add_pad` exposes the late padding adjustment path used after serialization.

## Control Flow
The header’s comments describe the intended framing workflow. Callers initialize a typed frame struct, reset an `nghttp2_bufs`, serialize into it, optionally add padding, then pass the resulting bytes to transport code. On receive paths, callers parse the 9-byte frame header first, then dispatch to payload-specific unpackers. HEADERS and PUSH_PROMISE are explicitly special-cased because they may serialize across multiple frame buffers with CONTINUATION frames and require HPACK integration.

## Dependencies
- `<nghttp2/nghttp2.h>` for public frame structs and enums.
- `nghttp2_hd.h` for HPACK deflater/inflater types used by header-block packers.
- `nghttp2_buf.h` for buffer sinks.

## Integration Points
- `nghttp2_frame.c` implements this full API surface.
- HPACK code in `nghttp2_hd.*` is coupled here through header compression function signatures and size-bound comments.
- Session logic elsewhere will use these declarations as the internal frame codec boundary.

## Risks
- The header carries many ownership contracts in comments rather than in types; misreading them would cause leaks or double-frees.
- It mixes ordinary frame handling with extension-frame payload conventions, so change coordination across modules is required when new extensions are added.
- Several comments refer to caller obligations such as calling `nghttp2_bufs_reset` first; these are preconditions rather than enforced guarantees.

## Test/Build Signals
- The presence of helper entry points specifically described for unit testing in the comments indicates the frame codec is expected to be tested directly, not only through end-to-end sessions.
- Protocol constant definitions here are natural anchors for bounds tests around frame size, padding, and settings validation.
