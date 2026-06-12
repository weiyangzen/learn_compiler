# Research: sources/cmake/Utilities/cmcurl/lib/http_aws_sigv4.h

## Purpose
`http_aws_sigv4.h` is the narrow internal declaration point for AWS SigV4 request signing. It exposes the single request-output function used by higher-level HTTP code.

## Important APIs/Data Structures
- `Curl_output_aws_sigv4(struct Curl_easy *data)`: creates and attaches SigV4 authorization material to the current request.
- Includes `curlx/dynbuf.h` and `urldata.h`, signaling that the implementation works directly with internal request state and dynamic header/path buffers.

## Control Flow
- The header itself contains no logic, but its single-function surface shows the design choice: signing is treated as a late request mutation driven entirely from `Curl_easy` state rather than from a standalone request object.

## Dependencies
- Requires `curl_setup.h`, `curlx/dynbuf.h`, and `urldata.h`.
- Assumes the caller already populated request metadata such as method, URL pieces, credentials, and outgoing headers.

## Integration Points
- Included by HTTP request-building code that wants to add SigV4 auth without depending on the large implementation file directly.
- Because the interface takes only `Curl_easy`, the signing logic integrates with libcurl's central per-transfer state rather than a separate auth context.

## Risks
- The interface is intentionally minimal, which keeps call sites simple but hides the number of required preconditions. Incorrect or incomplete `Curl_easy` state will surface only as runtime signing failures.

## Test/Build Signals
- There are no compile-time feature guards in this header itself; availability is determined by whether the implementation is compiled into the build.
- Link success depends on `http_aws_sigv4.c` being present in the configured HTTP-capable build.
