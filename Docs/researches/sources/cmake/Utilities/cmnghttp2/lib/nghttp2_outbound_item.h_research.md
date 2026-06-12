# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_outbound_item.h

## Purpose
This header defines the internal representation of outbound frames, their auxiliary bookkeeping, data-provider version adapters, and a basic outbound FIFO queue.

## Important APIs/Data Structures
- `nghttp2_data_provider_wrap`: tagged union that can hold v1 or v2 data-provider callbacks while preserving the common source field.
- Auxiliary payload structs:
  - `nghttp2_headers_aux_data`
  - `nghttp2_data_aux_data`
  - `nghttp2_goaway_aux_data`
  - `nghttp2_ext_aux_data`
  - union `nghttp2_aux_data`
- `nghttp2_outbound_item` contains:
  - `nghttp2_frame frame`
  - embedded `nghttp2_ext_frame_payload`
  - aux data
  - scheduling field `cycle`
  - queue link `qnext`
  - flag `queued`
- `nghttp2_outbound_queue` tracks `head`, `tail`, and count `n`.
- Declares wrap helpers, item lifecycle helpers, queue init/push/pop, and convenience macros for top and size.

## Control Flow
- The header exposes the state higher-level send logic mutates:
  - `cycle` participates in priority comparison,
  - aux structs carry metadata not representable inside `nghttp2_frame`,
  - queue linkage supports FIFO staging.

## Dependencies
- Includes public `nghttp2/nghttp2.h`, internal `nghttp2_frame.h`, and `nghttp2_mem.h`.
- Depends on public and internal frame definitions remaining layout-compatible with this wrapper.

## Integration Points
- DATA and HEADERS submission paths use the provider wrapper and aux structs to carry stream-local send state.
- Scheduling code can compare `cycle` across items while queue code links them in submission order.
- Extension frame serialization uses `ext_frame_payload` as an embedded storage optimization.

## Risks
- The struct is densely packed with send-path assumptions; changing field meaning can break scheduling, serialization, or cleanup in multiple places.
- The tagged union for provider versions requires callers to respect `version` before interpreting the callback layout.
- `queued` is advisory internal state and can become inconsistent if not maintained by all queueing code.

## Test/Build Signals
- Header changes should trigger compile failures in frame submission and scheduling code.
- Runtime coverage should include DATA provider v1/v2 paths, GOAWAY flags, extension frame handling, and queue operations.
