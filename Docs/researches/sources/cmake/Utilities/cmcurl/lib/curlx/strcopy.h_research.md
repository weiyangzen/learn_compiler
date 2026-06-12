# Research: sources/cmake/Utilities/cmcurl/lib/curlx/strcopy.h

## Purpose
- Declares a bounded copy helper that takes an explicit source length.

## Important APIs/Data Structures
- Declares `curlx_strcopy(char *dest, size_t dsize, const char *src, size_t slen);`.

## Control Flow
- No runtime logic is present in the header.
- The API contract itself signals that callers must compute/pass the source length instead of relying on a trailing NUL scan.

## Dependencies
- Relies on common types from `curl_setup.h` via includers.

## Integration Points
- Used by helpers that want deterministic copy semantics and explicit destination-size control.

## Risks
- Caller-supplied `slen` must be correct; the function trusts it.

## Test/Build Signals
- Signals come from the implementation tests rather than the header.

