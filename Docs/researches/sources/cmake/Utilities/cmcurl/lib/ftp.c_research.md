# Research: sources/cmake/Utilities/cmcurl/lib/ftp.c

## Purpose
Implements curl’s full FTP protocol handler: connection setup, login, FTPS negotiation, path parsing, active/passive data channel orchestration, LIST/RETR/STOR command sequencing, wildcard downloads, transfer completion checks, reuse matching, and protocol registration.

## Important APIs/Data Structures
- Protocol entry points:
  - `ftp_setup_connection`
  - `ftp_connect`
  - `ftp_do`
  - `ftp_do_more`
  - `ftp_doing`
  - `ftp_done`
  - `ftp_disconnect`
  - `ftp_conns_match`
  - `Curl_protocol_ftp`
- Key internal state-machine helpers:
  - `ftp_state_low` / `ftp_state`
  - `ftp_pp_statemachine`
  - `ftp_statemach`
  - `ftp_block_statemach`
- Path and transfer helpers:
  - `ftp_parse_url_path`
  - `ftp_nb_type`
  - `ftp_state_*` family for login, directory navigation, SIZE/REST/TYPE, PASV/PORT, LIST/RETR/STOR, and response handling
  - `ftp_sendquote`
  - `ftp_regular_transfer`
- Wildcard support:
  - `init_wc_data`
  - `wc_statemach`
  - `wc_data_dtor`
- Core state:
  - `struct FTP` and `struct ftp_conn` from `ftp-int.h`
  - `struct pingpong` control protocol engine

## Control Flow
- Connection setup:
  - `ftp_setup_connection()` allocates easy-level and connection-level FTP state via metadata APIs, copies option-dependent strings, attaches destructors, derives `ftp->path`, applies `;type=` URL modifiers, and seeds mode flags.
  - `ftp_connect()` binds the ping-pong engine, optionally completes an already-present SSL filter on the control socket, initializes the protocol in `FTP_WAIT220`, and starts the FSM.
- Login / FTPS connect phase:
  - `ftp_pp_statemachine()` reads one full FTP response and dispatches by `ftpc->state`.
  - `FTP_WAIT220` routes to `ftp_wait_resp()`, which may start `AUTH SSL/TLS` or direct `USER`.
  - `FTP_AUTH`, `FTP_USER`, `FTP_PASS`, `FTP_ACCT`, `FTP_PBSZ`, `FTP_PROT`, `FTP_CCC`, `FTP_PWD`, `FTP_SYST`, and `FTP_NAMEFMT` collectively establish authentication, optional TLS on control/data channels, optional clear-command-channel downgrade, and working-directory context.
  - `ftp_pwd_resp()` parses the quoted 257 reply, stores `entrypath`, and mirrors it to `data->state.most_recent_ftp_entrypath` for `getinfo`.
- Path parsing and directory strategy:
  - `ftp_parse_url_path()` URL-decodes the path, splits directories according to `FTPFILE_NOCWD`, `FTPFILE_SINGLECWD`, or `FTPFILE_MULTICWD`, chooses `ftpc->file`, and determines whether `cwddone` can be skipped due to absolute paths or connection reuse with the same previous path.
- DO phase:
  - `ftp_do()` optionally installs LF-conversion writers, runs wildcard state handling when enabled, otherwise parses the URL path, then calls `ftp_regular_transfer()`.
  - `ftp_regular_transfer()` resets progress, runs `ftp_perform()`, and if the DO phase completed immediately, finishes it via `ftp_dophase_done()`.
  - `ftp_perform()` starts prequote handling and drives the FSM until either the DO phase completes or a data connection remains pending.
- Data-connection and transfer preparation:
  - `ftp_do_more()` continues any pending secondary-socket connect or accept, retries EPSV-to-PASV fallback, decides LIST vs RETR vs STOR, sets transfer type with `ftp_nb_type()`, applies range handling, and triggers the next FSM steps until the data phase is truly initiated.
  - Active and passive data-channel setup is handled through `ftp_state_use_port`, `ftp_state_use_pasv`, `ftp_state_pasv_resp`, and `ftp_state_port_resp`.
- Transfer completion:
  - `ftp_done()` classifies fatal vs survivable errors for control-connection reuse, sends `ABOR` for partial-download stop cases, closes the secondary socket, reads the final control reply when expected, verifies byte counts for uploads/downloads, updates remembered `prevpath`, and optionally sends postquote commands.
- Wildcard mode:
  - `wc_statemach()` drives a higher-level loop over LIST parsing and per-file transfers:
    - `CURLWC_INIT` prepares parser state and rewrites write callbacks to `Curl_ftp_parselist`
    - `CURLWC_MATCHING` restores callbacks and validates parsed matches
    - `CURLWC_DOWNLOADING` picks one file, runs chunk-begin callbacks, skips non-files, rewrites `ftp->path`, reparses URL path, and removes processed list nodes
    - `CURLWC_SKIP` and `CURLWC_CLEAN` invoke callbacks and final cleanup
- Teardown:
  - `ftp_disconnect()` marks shutdown and tries `QUIT` only when the control channel still looks valid.
  - metadata destructors free per-easy and per-connection FTP state.

## Dependencies
- Heavy integration with curl core:
  - `urldata.h`, `connect.h`, `cfilters.h`, `cf-socket.h`
  - `transfer.h`, `progress.h`, `multiif.h`
  - `vtls/vtls.h` for FTPS
  - `pingpong` framework via `ftp-int.h`
  - `ftplistparser.h` for wildcard LIST parsing
  - `url.h`, `escape.h`, `curl_range.h`, `parsedate.h`, `http_proxy.h`
- Uses resolver, socket, address, and select utilities for PORT/PASV negotiation.
- Build gated by `CURL_DISABLE_FTP`.

## Integration Points
- Registered through `Curl_protocol_ftp`, so the transfer engine calls into this file for all FTP operations.
- `getinfo.c` consumes `data->state.most_recent_ftp_entrypath` written here.
- `ftplistparser.c` is installed temporarily as the write callback during wildcard LIST parsing.
- Connection reuse logic depends on `ftp_conns_match()` comparing auth, SSL, and CCC semantics.
- User callbacks:
  - wildcard chunk callbacks
  - fnmatch callback indirectly through parser
  - standard write/read callbacks on data transfers

## Risks
- The state machine is large and highly stateful; adding features can easily create response-code regressions or impossible state transitions.
- Control/data channel lifetime handling is subtle, especially around partial transfers, FTPS, CCC, NAT timeouts, and passive/active fallback.
- Path reuse optimization with `prevpath` can cause incorrect CWD decisions if cleanup or path normalization changes.
- Wildcard mode temporarily overwrites user write callbacks and output handles; cleanup on every error path must remain exact.
- Transfer verification mixes protocol replies, byte counters, range logic, and optional CRLF/ASCII conversions, so false partial-file errors are possible if those invariants drift.

## Test/Build Signals
- Debug traces name every FTP state; mismatch between enum order and name table is an immediate maintenance smell.
- The file references many distinct curl error codes rather than embedded unit IDs; practical confidence comes from FTP/FTPS integration tests covering:
  - login and account flows
  - AUTH TLS/SSL and CCC
  - LIST/RETR/STOR
  - EPSV/PASV/PORT/EPRT behavior
  - wildcard downloads
  - connection reuse and remembered directories
  - partial transfer and timeout handling
