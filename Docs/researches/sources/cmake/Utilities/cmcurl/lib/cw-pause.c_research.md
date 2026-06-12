# Research: sources/cmake/Utilities/cmcurl/lib/cw-pause.c

## Purpose
Implements an intermediate writer that buffers data when a transfer is paused, especially to absorb data already in flight or content-decoder expansion, and later forwards it downstream when the pause is lifted.

## Important APIs/data structures
- `struct cw_pause_buf`: linked nodes wrapping a `bufq` and the original `CLIENTWRITE_*` type bits.
- `struct cw_pause_ctx`: writer context with head buffer and total buffered byte count.
- `Curl_cwt_pause`: exported writer type registration.
- `Curl_cw_pause_flush(struct Curl_easy *data)`: public helper to drain this writer if present.

## Control flow
- `cw_pause_write()` first tries to flush old buffered data if the transfer is no longer paused.
- If there is no pending buffer and the transfer is active, it streams data directly to the next writer, possibly chunking decoded body data into `CW_PAUSE_DEC_WRITE_CHUNK` pieces to reduce pause-buffer pressure.
- Once pausing is in effect or a downstream writer leaves buffered state behind, it appends data into `bufq` instances, reusing the current body buffer when possible.
- `cw_pause_flush()` walks to the tail of the linked list so replay order matches original arrival order, writes either full chunks or reduced decoded-body chunks downstream, updates `buf_total`, and removes emptied nodes.
- End-of-stream markers with `CLIENTWRITE_EOS` can be replayed even when the queue contains zero bytes.

## Dependencies
- `bufq.h` for variable-capacity buffering.
- `cfilters.h` writer-stack APIs, `sendf.h`, `curl_trc.h`, `urldata.h`.
- Works closely with downstream [`cw-out.c`](sources/cmake/Utilities/cmcurl/lib/cw-out.c).

## Integration points
- Inserted into the client-writer stack ahead of `cw-out`.
- Consults `Curl_cwriter_is_paused()` and `Curl_cwriter_is_content_decoding()` to match transfer state.
- Flushed explicitly by `Curl_cw_out_unpause()` and `Curl_cw_out_done()`.

## Risks
- Ordering relies on linked-list reversal logic similar to `cw-out`; changing insertion/flush order can corrupt callback replay order.
- Decoding mode alters chunk sizes, so throughput and buffering behavior differ between raw and decoded bodies.
- The body queue uses soft limits and no spare buffers; under extreme pause/load conditions memory growth is still bounded only by available allocation and upstream limits.

## Test/build signals
- Trace points log direct writes, buffering, and flush sizes, making pause behavior observable.
- Good regression targets are EOS-only nodes, decoding chunk boundaries, and replay ordering across mixed write types.
