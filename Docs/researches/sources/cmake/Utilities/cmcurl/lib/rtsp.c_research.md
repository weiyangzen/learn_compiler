# Research: sources/cmake/Utilities/cmcurl/lib/rtsp.c

## Purpose
`rtsp.c` implements libcurl's RTSP protocol handler on top of substantial HTTP reuse, while adding RTSP-specific request construction, CSeq and Session validation, SETUP transport parsing, and interleaved RTP-over-RTSP receive handling.

## Important APIs/Data Structures
- `struct rtsp_conn` is per-connection state for interleaved RTP parsing: staging buffer, current RTP channel, expected packet length, parser state, and whether header parsing is active.
- `struct RTSP` is per-request state containing sent and received CSeq values.
- `rtp_parse_st` models the RTP framing parser over `$`, channel, length, and payload phases.
- Core hooks are `rtsp_setup_connection`, `rtsp_connect`, `rtsp_do`, `rtsp_done`, `rtsp_rtp_write_resp`, `rtsp_rtp_write_resp_hd`, and `Curl_rtsp_parseheader`.
- Helpers like `rtsp_setup_body`, `rtsp_parse_transport`, `rtsp_filter_rtp`, and `rtp_client_write` provide the RTSP/RTP-specific behaviors missing from generic HTTP code.

## Control Flow
- `rtsp_setup_connection` allocates connection and request metadata and initializes the RTP buffer.
- `rtsp_connect` seeds RTSP client/server CSeq counters and resets channel state.
- `rtsp_do` builds an RTSP request line and headers according to `data->set.rtspreq`, enforcing request-specific requirements such as session IDs for most non-SETUP follow-up operations and a `Transport:` header for SETUP.
- Request construction reuses HTTP-style auth, user-agent, referer, range, time-condition, and custom-header helpers. `rtsp_setup_body` configures request-body readers for ANNOUNCE and parameter methods.
- For `RTSPREQ_RECEIVE`, the handler skips request sending and only prepares to receive interleaved data.
- Response processing is specialized through `rtsp_rtp_write_resp`: it alternates between HTTP-like header parsing and RTP extraction. `rtsp_filter_rtp` scans the byte stream, buffers partial `$`-framed RTP packets, validates channels against the negotiated transport mask, and dispatches complete RTP packets through either `CURLOPT_INTERLEAVEFUNCTION` or the normal write callback.
- `Curl_rtsp_parseheader` records `CSeq`, learns or validates the `Session:` id, and extracts interleaved channel assignments from `Transport:` response headers.
- `rtsp_done` delegates to HTTP cleanup but adds RTSP-specific CSeq checks and RECEIVE-mode connection-closure validation.

## Dependencies
- Strong dependency on HTTP internals: `Curl_http_output_auth`, `Curl_http_done`, `Curl_http_write_resp_hds`, `Curl_http_follow`, and `Curl_http_perform_pollset`.
- Uses generic request and transfer layers, connection metadata helpers, string parsers, dynbuf/bufref helpers, and progress/time support.

## Integration Points
- Registered as `Curl_protocol_rtsp` and exposed via the `rtsp` scheme in `protocol.c`.
- Shares much of the HTTP send/receive path while intercepting body/header writes to extract RTP frames.
- Uses application callback options specific to RTSP interleaving such as `CURLOPT_INTERLEAVEFUNCTION` and `CURLOPT_INTERLEAVEDATA`.

## Risks
- Interleaved RTP parsing is stateful and byte-stream-oriented. Errors in channel validation, length parsing, or partial-buffer carryover can corrupt media delivery or misclassify body bytes as RTP.
- The handler mixes HTTP and RTSP semantics. Incorrect assumptions in shared helpers can surface as RTSP-specific request/response bugs.
- RECEIVE mode intentionally treats network chunks as bounded processing units; interaction with EOS and incomplete RTP frames must stay precise.
- Session and CSeq enforcement are strict by design and can reject nonconforming servers that looser clients might tolerate.

## Test/Build Signals
- Entire implementation is gated by `!CURL_DISABLE_RTSP`.
- Runtime behavior depends on HTTP being present enough to supply the reused helpers.
- There are no `UNITTEST` hooks in this file; validation relies on end-to-end RTSP control flows and interleaved RTP callback behavior.
