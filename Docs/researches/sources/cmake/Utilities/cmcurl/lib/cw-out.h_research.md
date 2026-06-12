# Research: sources/cmake/Utilities/cmcurl/lib/cw-out.h

## Purpose
Declares the terminal client-writer type that delivers transfer data to application callbacks and exposes helper functions for pause-state inspection and draining.

## Important APIs/data structures
- `extern const struct Curl_cwtype Curl_cwt_out;`
- `bool Curl_cw_out_is_paused(struct Curl_easy *data);`
- `CURLcode Curl_cw_out_unpause(struct Curl_easy *data);`
- `CURLcode Curl_cw_out_done(struct Curl_easy *data);`

## Control flow
- No runtime logic in the header.

## Dependencies
- `curl_setup.h` and forward declaration of `struct Curl_easy`.
- Implementation in [`cw-out.c`](sources/cmake/Utilities/cmcurl/lib/cw-out.c).

## Integration points
- Included where writer stacks are assembled or pause completion needs to flush application-visible output.

## Risks
- Documentation notes that unpause may flush buffered data immediately, so callers must be prepared for callback re-entry.

## Test/build signals
- Header-only surface; behavior is exercised through pause/unpause integration tests around the writer stack.
