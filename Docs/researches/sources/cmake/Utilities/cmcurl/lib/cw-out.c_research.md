# Research: sources/cmake/Utilities/cmcurl/lib/cw-out.c

## Purpose
Implements the terminal client-writer in the transfer writer stack. It is responsible for delivering response body and headers to user callbacks, handling callback-driven receive pauses, buffering undelivered data, replaying it on unpause, and preventing duplicate callback invocations after a hard write error.

## Important APIs/data structures
- `struct cw_out_buf`: linked buffer node storing a `dynbuf` and a `cw_out_type`.
- `struct cw_out_ctx`: writer instance state with buffer chain plus `paused` and `errored` flags.
- `Curl_cwt_out`: exported `Curl_cwtype` registration for the writer stack.
- Public helpers: `Curl_cw_out_is_paused`, `Curl_cw_out_unpause`, `Curl_cw_out_done`.
- Key internals: `cw_get_writefunc`, `cw_out_cb_write`, `cw_out_ptr_flush`, `cw_out_flush_chain`, `cw_out_append`, `cw_out_do_write`.

## Control flow
- `cw_out_init()` starts with an empty buffer chain.
- `cw_out_write()` maps incoming `CLIENTWRITE_*` flags to body or header output classes and routes them through `cw_out_do_write()`.
- `cw_out_do_write()` first tries to flush incompatible buffered data, then either writes directly to callbacks or appends remainder into pause buffers.
- `cw_out_cb_write()` runs the user callback inside `Curl_set_in_callback()`, translates `CURL_WRITEFUNC_PAUSE` into receive pause plus `CURLE_AGAIN`, treats `CURL_WRITEFUNC_ERROR` and short writes as `CURLE_WRITE_ERROR`, and updates progress delivery counts for body output.
- Buffered replay is LIFO in storage but reversed during flush by recursively walking to the tail, so headers/body are replayed in original arrival order.
- `Curl_cw_out_unpause()` clears the pause flag, flushes upstream pause buffers first via `Curl_cw_pause_flush()`, then replays local output buffers.
- `Curl_cw_out_done()` performs the same flush path but forces full end-of-stream draining.

## Dependencies
- Writer-stack abstractions from `cfilters.h`.
- `urldata.h` for callback configuration and connection state.
- `sendf.h`, `transfer.h`, `progress.h`, `multiif.h`, and `curl_trc.h`.
- `cw-pause.h` to flush the upstream pause writer before replaying callback-local buffers.
- `dynbuf` helpers and `DYN_PAUSE_BUFFER` limit through shared headers.

## Integration points
- Installed as the final writer in a transfer’s client-writer chain.
- Consumes `data->set.fwrite_func`, `fwrite_header`, `writeheader`, and progress counters.
- Cooperates with `curl_easy_pause()` through `Curl_xfer_pause_recv()` and `Curl_cw_pause_flush()`.

## Risks
- Pause buffering is capped by `DYN_PAUSE_BUFFER`; large stalled callbacks convert to `CURLE_TOO_LARGE`.
- Error handling is intentionally sticky: once `errored`, later flushes refuse to re-invoke callbacks. That avoids duplicate delivery but changes recovery expectations.
- Protocols marked `PROTOPT_NONETWORK` cannot honor callback pause requests and instead hard-fail.

## Test/build signals
- The file documents issue-driven behavior (`issue #13337`) around avoiding duplicate callback delivery after errors.
- Rich trace logging with `CURL_TRC_WRITE` provides strong runtime observability.
- Good targets for tests are pause/replay ordering, zero-length body notifications, sticky error state, and mixed header/body buffering.
