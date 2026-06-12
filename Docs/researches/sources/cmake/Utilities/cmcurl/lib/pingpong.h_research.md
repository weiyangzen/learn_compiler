# Research: sources/cmake/Utilities/cmcurl/lib/pingpong.h

## Purpose
`pingpong.h` defines the reusable command/response abstraction for libcurl's text protocols. It is the contract between generic send/read machinery and protocol-specific response parsers and state machines.

## Important APIs/Data Structures
- `curl_pp_transfer` classifies whether a protocol command should transfer a body, only informational response text, or nothing.
- `struct pingpong` holds send and receive dynbufs, outstanding send slices, response timing, overflow handling, and required callback pointers.
- `PINGPONG_TIMEOUT_MS` is the default server-response timeout for these protocols.
- `PINGPONG_SETUP(pp, s, e)` binds protocol-specific `statemachine` and `endofresp` callbacks.
- Public helpers include `Curl_pp_statemach`, `Curl_pp_init`, `Curl_pp_state_timeleft_ms`, `Curl_pp_sendf`, `Curl_pp_vsendf`, `Curl_pp_readresp`, `Curl_pp_flushsend`, `Curl_pp_pollset`, `Curl_pp_disconnect`, and `Curl_pp_moredata`.

## Control Flow
- No executable flow lives in the header, but it defines the lifecycle that protocols must follow: initialize with `Curl_pp_init`, set callbacks, use send/read helpers during connect and command phases, and tear down with `Curl_pp_disconnect`.

## Dependencies
- Depends on `curl_setup.h`, `struct connectdata`, libcurl dynbuf types, and `struct curltime`.
- Consumers depend on `easy_pollset` and the connection socket model exposed elsewhere in libcurl.

## Integration Points
- Used directly by POP3 and other line-oriented protocols.
- The callback signatures make the protocol layer responsible for response classification while the generic layer owns transport buffering and timeout logic.

## Risks
- The interface is low-level and stateful; incorrect initialization or missing callback setup will fail at runtime rather than compile time.
- `pending_resp`, `overflow`, and `nfinal` are protocol-visible implementation details, so changes here can ripple into multiple handlers.

## Test/Build Signals
- `USE_PINGPONG` is defined only when at least one relevant protocol is enabled.
- Build breakage in dependent protocols is the main guard against interface drift; there are no header-local tests.
