# Research: sources/cmake/Utilities/cmcurl/lib/curlx/base64.h

## Purpose
- Declares the internal Base64 helper API and the guardrail constant used to reject implausibly large encode requests.

## Important APIs/Data Structures
- Declares `curlx_base64_encode`, `curlx_base64url_encode`, and `curlx_base64_decode`.
- Exposes `curlx_base64encdec[]`, the standard Base64 alphabet.
- Defines `CURL_MAX_BASE64_INPUT` as `16000000`.

## Control Flow
- No runtime control flow exists in the header.
- The notable policy encoded here is the maximum accepted encode input size, which the implementation uses as a safety check.

## Dependencies
- Relies on `curl_setup.h` types through includers even though the header body is minimal.

## Integration Points
- Consumers get a stable encode/decode contract without needing to know whether they want standard or URL-safe output.
- The exported alphabet table can be reused by nearby code that needs the canonical character ordering.

## Risks
- Header is thin, so misuse risk is mostly about caller ownership of returned buffers and respecting the size contract enforced in the implementation.

## Test/Build Signals
- Test/build confidence depends on the implementation tests rather than the header itself.
- The explicit input limit is a useful invariant for fuzzing and regression tests.

