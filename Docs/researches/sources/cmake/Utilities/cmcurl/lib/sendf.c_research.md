# Research: sources/cmake/Utilities/cmcurl/lib/sendf.c

## Purpose
This file implements cmcurl’s client-facing data pipeline. It builds chained writer stages for received data and chained reader stages for upload data, handling decoding phases, progress accounting, pausing, rewind, line-ending conversion, and callback dispatch.

## Important APIs/data structures
- Writer-side lifecycle: `Curl_client_write`, `Curl_client_cleanup`, `Curl_client_reset`, `Curl_client_start`.
- Writer abstractions: `struct Curl_cwriter`, `struct Curl_cwtype`, `Curl_cwriter_create/add/free/get_by_*`.
- Built-in writers:
  - `cw_raw`: verbose raw-body tracing.
  - `cw_download`: enforces body semantics, download limits, file size checks, progress, EOS handling.
- Reader-side lifecycle: `Curl_client_read`, `Curl_creader_*`.
- Reader abstractions: `struct Curl_creader`, `struct Curl_crtype`.
- Built-in readers:
  - `cr_in`: reads from client callback/stream, supports pause/rewind/resume.
  - `cr_lc`: CRLF line conversion layer.
  - `cr_null`: immediate EOS.
  - `cr_buf`: fixed in-memory buffer reader.

## Control flow
For downloads, the first `Curl_client_write()` lazily initializes the writer stack: output writer, pause writer, protocol/download writer, and raw tracer. Data then flows phase-ordered through the chain. `cw_download_write()` distinguishes headers/info from body bytes, starts transfer timers, enforces `no_body`, `maxdownload`, and `max_filesize`, updates byte counters, and reports partial/truncated conditions. For uploads, `Curl_client_read()` lazily creates a default `cr_in` reader if none exists, starts upload rate limiting, clamps reads to rate limits, and then delegates into the reader chain. Reader helpers handle rewind requests, pause state, offset resume, optional CRLF conversion, and EOS propagation.

## Dependencies
- `urldata.h`
- `sendf.h`
- `transfer.h`, `cfilters.h`, `connect.h`
- `cw-out.h`, `cw-pause.h`
- `multiif.h`, `progress.h`
- Buffer/rate-limit helpers visible through included headers

## Integration points
- Protocol implementations call `Curl_client_write()` to deliver payload/header data to application callbacks.
- Uploading protocols call `Curl_client_read()` to source outgoing bytes.
- Pause/unpause and retry logic depend on the rewind and pause controls implemented here.
- SMB in this subset uses both `Curl_client_write()` and `Curl_client_read()` for file transfers.

## Risks
- The chain model is flexible but phase ordering mistakes can subtly change semantics.
- Upload rewind depends on callback support (`seek_func`, `ioctl_func`, or `fseek` on `fread` streams); unsupported retries fail hard.
- Body limiting and EOS checks can produce partial-file errors if protocol layers misreport sizes.
- Line conversion changes byte counts and makes total length indeterminate.

## Test/build signals
- Useful signals include paused upload/download paths, retries requiring rewind, line-conversion transfers, and max-size enforcement.
- Debug tracing macros (`CURL_TRC_READ`, `CURL_TRC_WRITE`) indicate this file is expected to be heavily instrumented during development.
- Successful builds require the linked reader/writer support modules and request fields on `struct Curl_easy`.
