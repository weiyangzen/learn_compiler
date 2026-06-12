# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_submit.h

## Purpose
`nghttp2_submit.h` is a tiny internal header that exposes the shared DATA-submission helper used inside nghttp2's submission layer. It exists to let other internal code queue DATA frames using a wrapped data-provider abstraction without going through the public API surface.

## Important APIs/Data Structures
- `nghttp2_submit_data_shared(nghttp2_session *session, uint8_t flags, int32_t stream_id, const nghttp2_data_provider_wrap *dpw)`: internal helper that creates and queues a DATA outbound item using the already-normalized provider wrapper.
- Dependencies in the signature show the contract revolves around `nghttp2_session`, stream IDs, flags, and `nghttp2_data_provider_wrap`.

## Control Flow
The header itself contains no logic. Its role in control flow is to make the shared DATA queueing helper callable from other nghttp2 internals after public `nghttp2_data_provider` or `nghttp2_data_provider2` inputs have been normalized into a `nghttp2_data_provider_wrap`.

## Dependencies
- Public `<nghttp2/nghttp2.h>`.
- Internal `nghttp2_outbound_item.h`, which provides the wrapped provider type and outbound-item context.

## Integration Points
- Implemented by `nghttp2_submit.c`.
- Used wherever internal code needs the common DATA-queueing path without duplicating provider wrapping logic.

## Risks
- The header is intentionally narrow, so any change to `nghttp2_data_provider_wrap` or session queueing semantics forces downstream internal callers to stay in lockstep.
- Because it exposes only a low-level helper, callers are responsible for performing higher-level role and stream validation before invoking it if needed.

## Test/Build Signals
- Build significance is mainly compile-time coupling: if the wrapped provider or outbound-item definitions move, this header breaks quickly.
- Runtime behavior is driven by `nghttp2_submit.c`; tests for the helper would typically be indirect through DATA submission paths.
