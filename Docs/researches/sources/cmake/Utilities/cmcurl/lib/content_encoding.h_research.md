# Research: sources/cmake/Utilities/cmcurl/lib/content_encoding.h
## Purpose
Declares the public surface of the content-decoding subsystem used by HTTP receive code. It is the narrow interface between header parsing logic and the implementation in `content_encoding.c`.

## Important APIs/Data Structures
The file forward-declares `struct Curl_cwriter` and exposes two functions: `Curl_get_content_encodings()` for generating the advertised encoding list, and `Curl_build_unencoding_stack()` for constructing the decoder stack from header values. There are no concrete data structures defined here.

## Control Flow
There is no runtime logic in the header. Control flow is compile-time only: callers include this header, then dispatch into the implementation based on received encodings and transfer/content decode phase.

## Dependencies
It includes `curl_setup.h` for common curl types and macros. The only direct structural dependency is the forward declaration of `struct Curl_cwriter`, avoiding a heavier include.

## Integration Points
The declaration set is intentionally small, which keeps HTTP protocol code coupled only to decoder construction and capability advertisement. Any code that wants to enable auto-decoding or advertise `Accept-Encoding` support must pass through these entry points.

## Risks
Because the header hides all internal decoder types, callers must trust implementation-side phase validation and ownership semantics. The allocated string returned by `Curl_get_content_encodings()` is caller-owned, so misuse can leak memory.

## Test/Build Signals
There are no feature guards in the header itself; build variance is handled in the `.c` file. The small API surface suggests tests should focus on returned encoding strings and correct success/failure from stack construction.
