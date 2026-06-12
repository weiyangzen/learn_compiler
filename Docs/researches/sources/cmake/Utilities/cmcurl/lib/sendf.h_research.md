# Research: sources/cmake/Utilities/cmcurl/lib/sendf.h

## Purpose
This header defines the internal abstractions for moving data between protocol code and the application. It formalizes writer phases for received data, reader phases for upload data, and the control/lifecycle APIs around those chains.

## Important APIs/data structures
- Client write flags: `CLIENTWRITE_BODY`, `CLIENTWRITE_INFO`, `CLIENTWRITE_HEADER`, plus modifiers such as `STATUS`, `CONNECT`, `1XX`, `TRAILER`, `EOS`, and `0LEN`.
- Writer model:
  - `Curl_cwriter_phase`
  - `struct Curl_cwtype`
  - `struct Curl_cwriter`
  - APIs such as `Curl_cwriter_create`, `Curl_cwriter_add`, `Curl_cwriter_write`, `Curl_cwriter_unpause`
- Reader model:
  - `Curl_creader_phase`
  - `Curl_creader_cntrl`
  - `struct Curl_crtype`
  - `struct Curl_creader`
  - APIs such as `Curl_creader_create`, `Curl_creader_add`, `Curl_client_read`, `Curl_creader_resume_from`, `Curl_creader_done`
- High-level entry points: `Curl_client_write`, `Curl_client_cleanup/reset/start`

## Control flow
This is a declarative header, but its comments encode important ordering rules. Writers run in ascending phase order from raw capture through transfer/content decoding to the final client sink. Readers run in ascending phase order from network-facing encoders back to the client source. Additions are inserted at the front of their phase, so add order matters within a phase. Control opcodes allow rewind, unpause, and EOS clearing on reader chains.

## Dependencies
- `curl_setup.h`
- curl types such as `CURLcode`, `curl_off_t`, `curl_read_callback`
- `struct Curl_easy`

## Integration points
- Protocol handlers use `Curl_client_write()` and `Curl_client_read()` rather than talking to callbacks directly.
- Reader and writer extensions from other source files plug into the type/phase interfaces defined here.
- `sendf.c` provides the concrete default implementations.

## Risks
- These APIs rely on strict ownership and phase discipline; a mis-phased reader/writer can transform data at the wrong layer.
- The callback contract is nuanced: BODY, INFO, and HEADER are not meant to be mixed.
- Reader resume and total-length behavior become approximate once transform readers are inserted.

## Test/build signals
- Good signals are compile-time conformance of all reader/writer implementations to the declared function tables.
- Runtime coverage should include headers vs body writes, EOS propagation, pause/unpause, rewind, and transformed-length readers.
