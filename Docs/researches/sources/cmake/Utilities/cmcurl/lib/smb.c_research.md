# Research: sources/cmake/Utilities/cmcurl/lib/smb.c

## Purpose
This file implements cmcurl’s SMB protocol handler, including connection setup, SMB1 negotiate/setup authentication, tree connect/open/transfer/close request sequencing, and event-driven integration with the generic transfer engine.

## Important APIs/data structures
- Protocol registration: `const struct Curl_protocol Curl_protocol_smb`.
- Connection metadata:
  - `enum smb_conn_state`
  - `struct smb_conn`
- Per-request metadata:
  - `enum smb_req_state`
  - `struct smb_request`
- Packed on-wire SMB structures:
  - `struct smb_header`
  - `struct smb_negotiate_response`
  - `struct smb_setup`
  - `struct smb_tree_connect`
  - `struct smb_nt_create` / response
  - `struct smb_read`, `struct smb_write`, `struct smb_close`, `struct smb_tree_disconnect`
- Key helpers:
  - `smb_setup_connection`, `smb_connect`
  - `smb_connection_state`, `smb_request_state`
  - `smb_send_*` message builders
  - `smb_recv_message`, `smb_send_and_recv`
  - `smb_pollset`

## Control flow
Setup allocates connection/request metadata and parses the SMB URL path into share plus backslash-normalized file path. Connect-time logic validates credentials, allocates send/receive buffers, derives user/domain, optionally completes SSL connection, sends SMB negotiate, receives the challenge, computes NTLM LM/NT responses, then sends setup/auth and captures the assigned UID. Request-time logic runs a separate state machine: tree connect, open, then either repeated read or repeated write based on `data->state.upload`, followed by close and tree disconnect. Each step sends one SMB message, drives partial send/recv with `Curl_xfer_send`/`Curl_xfer_recv`, and advances offsets, progress counters, filetime, and result codes. Uploads require a known input size; reads and writes integrate with `Curl_client_read()` and `Curl_client_write()`.

## Dependencies
- Feature guards `CURL_ENABLE_SMB` and `USE_CURL_NTLM_CORE`
- `urldata.h`, `url.h`, `sendf.h`, `cfilters.h`, `connect.h`, `progress.h`, `transfer.h`, `select.h`
- NTLM helpers from `curl_ntlm_core.h`
- endian and string helpers from `curl_endian.h`, `curlx/strcopy.h`

## Integration points
- Uses connection and easy-handle metadata stores via `Curl_conn_meta_set/get` and `Curl_meta_set/get`.
- Hooks into the generic protocol vtable for setup, connect, doing, and pollset callbacks.
- Relies on the generic client reader/writer pipeline for payload IO and progress reporting.

## Risks
- This is an SMB1 + NTLM-core implementation, which is legacy protocol surface and security-sensitive.
- Fixed message buffers and packed wire structs make bounds checking critical.
- Uploads fail if the input size is unknown.
- URL/share parsing and endian conversion are platform-sensitive, especially on big-endian builds.
- The code treats some SMB errors coarsely, mapping many failures to file-not-found/access-denied/send/recv errors.

## Test/build signals
- Hard build gates: `CURL_ENABLE_SMB` and `USE_CURL_NTLM_CORE`.
- Good runtime coverage includes negotiate/auth success and failure, download and upload paths, access-denied mapping, big-endian conversions, and partial send/recv behavior.
