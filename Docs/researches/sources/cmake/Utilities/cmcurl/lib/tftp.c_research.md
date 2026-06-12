# Research: sources/cmake/Utilities/cmcurl/lib/tftp.c

## Purpose
Implements curl's TFTP protocol handler on top of the generic transfer framework. The file owns TFTP request setup, option negotiation, a packet-driven state machine for upload/download, timeout and retry handling, and registration of the `Curl_protocol_tftp` vtable used by the rest of libcurl.

## Important APIs/data structures
- `struct tftp_conn`: per-connection protocol state stored via `Curl_conn_meta_set()`. It tracks packet buffers, socket, local/remote addresses, negotiated block size, block number, retry counters, timeout state, and pinned peer address.
- `struct tftp_packet`: thin wrapper around the raw packet buffer used for send/receive operations.
- State enums:
  - `tftp_state_t`: `START`, `RX`, `TX`, `FIN`.
  - `tftp_event_t`: protocol events such as `INIT`, `RRQ`, `WRQ`, `DATA`, `ACK`, `ERROR`, `OACK`, `TIMEOUT`.
  - `tftp_error_t`: maps remote and internal failures to curl error codes.
- Main entry points:
  - `tftp_setup_connection()`: normalizes `;mode=...` URL suffixes and marks UDP transport.
  - `tftp_connect()`: allocates protocol state, sizes packet buffers, binds the UDP socket if needed, and starts progress accounting.
  - `tftp_do()` / `tftp_doing()` / `tftp_multi_statemach()`: drive the protocol in multi mode.
  - `tftp_done()`: translates stored TFTP error state back to a final `CURLcode`.
- Helper routines:
  - `tftp_set_timeouts()`, `tftp_state_timeout()`: derive retry cadence from curl's overall timeout budget.
  - `tftp_parse_option_ack()`, `tftp_option_add()`: parse and emit RFC 2347/2348/2349 options.
  - `tftp_tx()`, `tftp_rx()`, `tftp_send_first()`: state-specific event handlers.

## Control flow
`tftp_do()` ensures `tftp_connect()` has created a `tftp_conn`, then calls `tftp_perform()`. `tftp_perform()` injects `TFTP_EVENT_INIT` into `tftp_state_machine()`, which routes work by `state->state`:
- `TFTP_STATE_START`: `tftp_send_first()` emits the initial RRQ/WRQ packet, including `tsize`, `blksize`, and `timeout` options unless disabled.
- `TFTP_STATE_RX`: `tftp_rx()` validates data block numbering, ACKs accepted blocks, writes payload to the client, and finishes when a short data block arrives.
- `TFTP_STATE_TX`: `tftp_tx()` validates ACK/OACK sequencing, refills the outgoing block from `Curl_client_read()`, sends data, and finishes after the final short block has been acknowledged.
- `TFTP_STATE_FIN`: terminal state.

During polling, `tftp_multi_statemach()` first checks `tftp_state_timeout()`. If a retry timer fired, it injects `TFTP_EVENT_TIMEOUT`; otherwise it probes socket readability and calls `tftp_receive_packet()`. That receive path pins the remote peer address on first packet, rejects packets from a different address later, decodes packet type, writes download payload before state dispatch, parses OACK options, updates progress, and then hands the event back to `tftp_state_machine()`.

`tftp_done()` does not tear down the protocol object directly; the connection metadata destructor `tftp_conn_dtor()` frees packet buffers and the state block when the connection metadata is released.

## Dependencies
- Core curl state and connection types from `urldata.h`.
- UDP/socket helpers and address abstractions from `cfilters.h`, `cf-socket.h`, `connect.h`, `sockaddr.h`, `select.h`.
- Generic transfer helpers from `transfer.h`, especially `Curl_xfer_setup_nop()`.
- Progress and timeout machinery from `progress.h` and `Curl_timeleft_ms()`.
- URL and string utilities from `url.h`, `escape.h`, `strcase.h`, `curlx/strparse.h`, `curlx/strcopy.h`, `curlx/strerr.h`.
- Platform socket headers and `sendto()/recvfrom()/bind()`.

## Integration points
- Exposes `Curl_protocol_tftp`, which plugs into curl's protocol dispatch table with handlers for setup, connect, do, doing, pollset, and done.
- Stores per-protocol state in connection metadata under `CURL_META_TFTP_CONN`.
- Uses generic client I/O callbacks:
  - `Curl_client_read()` for upload source data.
  - `Curl_client_write()` for download sink data.
- Reports transfer sizes and byte counts through `Curl_pgrs*()` APIs.
- Depends on the connection object being configured for UDP via `conn->transport_wanted = TRNSPRT_UDP`.

## Risks
- The TFTP state machine is sensitive to exact block-number semantics, including wraparound and a compatibility workaround for `tftpd-hpa`; regressions here can break large transfers.
- Peer pinning rejects packets from a different source address after the first packet. That is correct for TFTP server-port switching, but any mistake in the first captured address would abort the transfer.
- Timeout behavior is derived from curl's global deadline and converted to coarse per-retry intervals. Changes to this logic can produce too-aggressive retransmission or premature timeouts.
- Option negotiation assumes the server will not increase `blksize` beyond the client request. That is enforced as an error instead of reallocating buffers.
- The implementation writes downloaded data before dispatching the DATA event, so changes to ordering can affect duplicate-block handling and progress counters.

## Test/build signals
- Entire file is excluded by `#ifndef CURL_DISABLE_TFTP`.
- Build depends on socket support and the surrounding curl networking stack.
- Logging via `infof()` and `DEBUGF()` provides useful runtime signals for protocol traces.
- No local unit tests are declared in this file; validation is likely integration-oriented through TFTP transfer tests elsewhere in curl.
