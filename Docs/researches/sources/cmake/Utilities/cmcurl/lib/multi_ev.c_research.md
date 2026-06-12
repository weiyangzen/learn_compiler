# Research: sources/cmake/Utilities/cmcurl/lib/multi_ev.c

## Purpose
Maintains multi-handle socket event bookkeeping for curl's socket callback API. It tracks which transfers and connections are interested in each socket, computes diffs between previous and current pollsets, and issues `CURL_POLL_*` updates to the application.

## Important APIs/Data Structures
- `struct mev_sh_entry`: per-socket state with interested transfer IDs, optional owning connection, application `user_data`, announced action, and reader/writer reference counts.
- `CURL_META_MEV_POLLSET`: metadata key used to store the last pollset on either an easy handle or a connection.
- `Curl_multi_ev_assess_xfer()`, `Curl_multi_ev_assess_conn()`, and `Curl_multi_ev_assess_xfer_bset()`: recompute pollset state and notify the socket callback on change.
- `Curl_multi_ev_assign()`: binds application user data to a socket already known to the event layer.
- `Curl_multi_ev_dirty_xfers()`, `Curl_multi_ev_socket_done()`, `Curl_multi_ev_xfer_done()`, and `Curl_multi_ev_conn_done()`: cleanup and requeue helpers.

## Control Flow
- `Curl_multi_ev_init()` initializes the per-multi socket hash.
- `mev_assess()` asks either `Curl_multi_pollset()` or `Curl_conn_adjust_pollset()` for the current socket interests, loads or allocates the last pollset metadata, and passes both to `mev_pollset_diff()`.
- `mev_pollset_diff()` updates or creates `mev_sh_entry` records for each current socket, adjusts read/write reference counts, calls the application's socket callback when the aggregate action changes, and removes stale socket interests from the previous pollset.
- `mev_forget_socket()` issues a final `CURL_POLL_REMOVE` callback when a socket was previously announced, then deletes the socket hash entry.
- `Curl_multi_ev_dirty_xfers()` maps a socket event back to the transfer IDs and connection associated with that socket and marks them dirty so `multi.c` will rerun them.

## Dependencies
- Depends on `multihandle.h` for multi fields, `multiif.h` for dirty-transfer APIs and pollset calculation, and curl hash/bitset helpers for bookkeeping.
- Uses metadata storage on easy handles and connections to persist the last-seen pollset between reassessments.
- Uses the application's `socket_cb` stored in `struct Curl_multi`.

## Integration Points
- `multi.c` calls this module after transfer progress, on socket closure, during cleanup, and from `curl_multi_assign()`.
- Pollsets come from protocol-specific and connection-specific adjusters; this file is the bridge between those internal pollsets and the external `CURLMOPT_SOCKETFUNCTION`.
- Admin-handle wakeup handling in `multi.c` also uses this layer to expose the internal wakeup fd to socket-based applications.

## Risks
- Reader/writer reference counts must stay consistent with the union of transfer and connection interests on a socket; mismatches would generate incorrect aggregate actions.
- Socket reuse by the OS is explicitly considered; stale pollset metadata must be ignored when a transfer first appears on a socket again.
- The socket callback can abort by returning `-1`; this module propagates that by setting `multi->dead`, which is critical for global shutdown behavior.
- Missing cleanup on transfer or connection removal would leak stale socket entries and confuse future callbacks.

## Test/Build Signals
- Heavily instrumented with `CURL_TRC_M` debug traces and `DEBUGASSERT` checks around socket bookkeeping invariants.
- No local `@unittest` markers are present.
- Runtime correctness depends on builds that enable the socket callback API; when no `socket_cb` is installed, most operations become no-ops.
