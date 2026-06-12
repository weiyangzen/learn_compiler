# Research: sources/cmake/Utilities/cmcurl/lib/telnet.c

## Purpose
Implements curl's TELNET protocol handler, including option negotiation, suboption exchange, IAC escaping, incoming stream parsing, and the interactive loop that bridges network I/O with user input.

## Important APIs/Data Structures
- `TelnetReceive` enumerates parser states such as `CURL_TS_DATA`, `CURL_TS_IAC`, `CURL_TS_SB`, and `CURL_TS_SE`.
- `struct TELNET` stores RFC 1143 negotiation state arrays for local/remote options, preferred options, suboption settings, queued environment variables, parser buffers, and an output dynbuf.
- `init_telnet()`, `check_telnet_options()`, `telrcv()`, and `telnet_do()` are the core operational functions.
- Exported protocol hook is `const struct Curl_protocol Curl_protocol_telnet`.

## Control Flow
- `telnet_do()` allocates TELNET state, parses configured telnet options, then enters a blocking event loop that watches both the network socket and stdin or a user-provided read callback.
- Incoming bytes pass through `telrcv()`, a finite-state parser that strips TELNET command sequences, updates negotiation state, emits protocol replies, and forwards normal data to `Curl_client_write()`.
- Negotiation logic is split across RFC-1143-style helpers `set_remote_option()`, `set_local_option()`, `rec_will()`, `rec_wont()`, `rec_do()`, and `rec_dont()`.
- Outgoing user data goes through `send_telnet_data()`, which doubles `IAC` bytes so raw data is not misread as TELNET control traffic.
- `suboption()` and `sendsuboption()` handle TTYPE, XDISPLOC, NEW-ENVIRON, and NAWS option payloads.

## Dependencies
- Uses curl transfer, send, progress, and poll helpers from `transfer.h`, `sendf.h`, `progress.h`, and `select.h`.
- Depends on protocol constants from `arpa_telnet.h`.
- Option parsing uses `curlx/strparse.h` and case-insensitive comparison helpers.
- Platform-specific event handling diverges between Winsock `WaitForMultipleObjects()` and POSIX `poll`/`read`.

## Integration Points
- Registered through `Curl_protocol_telnet`, but unlike most curl protocols it runs an interactive loop rather than a request/response exchange.
- Stores per-easy state in metadata key `CURL_META_TELNET_EASY`.
- Reads configuration from `data->set.telnet_options`, `data->conn->user`, timeout settings, and custom read callbacks.

## Risks
- This handler is intentionally blocking and interactive, which differs from curl's usual streaming model and raises portability and responsiveness risks.
- RFC 1143 negotiation state is array-heavy and easy to break with small logic changes.
- Suboption handling rejects embedded `IAC` but still constructs outgoing option payloads manually; bounds and escaping need careful maintenance.
- The file contains platform-specific loop branches and notes a flaky `ECONNRESET` seen in test 1452 on macOS, indicating environment-sensitive behavior.

## Test/Build Signals
- Entire file is gated by `#ifndef CURL_DISABLE_TELNET`.
- Verbose diagnostics are extensive through `printoption()` and `printsub()`.
- There is an inline comment referencing `test 1452` on macOS, which is the clearest direct test signal in this file.
