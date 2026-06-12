# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_outbound_item.c

## Purpose
This file manages queued outbound frame wrappers. It normalizes data-provider storage, initializes outbound items, frees frame-specific resources according to frame type, and maintains a simple FIFO queue of outbound items.

## Important APIs/Data Structures
- Data-provider adapters:
  - `nghttp2_data_provider_wrap_v1`
  - `nghttp2_data_provider_wrap_v2`
- Item lifecycle:
  - `nghttp2_outbound_item_init`
  - `nghttp2_outbound_item_free`
- Queue operations:
  - `nghttp2_outbound_queue_init`
  - `nghttp2_outbound_queue_push`
  - `nghttp2_outbound_queue_pop`
- Depends on `nghttp2_outbound_item`, `nghttp2_aux_data`, and many `nghttp2_frame_*_free` routines from the frame layer.

## Control Flow
- The wrap helpers are null-tolerant; they return `NULL` if no provider was given and otherwise record which provider ABI version is active.
- `nghttp2_outbound_item_init` resets scheduling and queue-link fields and zeroes `aux_data`, but intentionally does not initialize `frame`.
- `nghttp2_outbound_item_free` switches on `frame->hd.type`:
  - core frame types call the corresponding frame-specific free routine,
  - extension frames use `aux_data.ext.builtin` to decide between generic extension cleanup and built-in extension-specific cleanup,
  - unknown built-in extension types hit `assert(0)`.
- Queue push/pop maintain singly linked `head`/`tail` pointers and count `n`.

## Dependencies
- Includes `nghttp2_outbound_item.h`, `<assert.h>`, and `<string.h>`.
- Relies on frame cleanup functions and frame type constants declared elsewhere in nghttp2.
- Uses `nghttp2_mem` only when a frame free routine needs allocator-aware cleanup.

## Integration Points
- Session send logic can store different DATA provider callback versions behind a single wrapper type.
- Outbound scheduling structures use `nghttp2_outbound_item` as the unit of transmission.
- The queue here is a lightweight staging FIFO distinct from the priority queue used for more policy-driven scheduling.

## Risks
- `nghttp2_outbound_item_free` assumes `frame` was initialized consistently with `aux_data`; mismatches can call the wrong destructor.
- The assert in the built-in extension branch means adding a new built-in extension requires updating this switch.
- Queue functions do not set `item->queued`; that flag is managed by higher-level code and can drift if callers forget.

## Test/Build Signals
- Build validation is strong because every free routine referenced here must remain declared and linked.
- Good tests are frame submission/cancelation paths, built-in extension transmission, and queue push/pop sequencing with empty-queue transitions.
