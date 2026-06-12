# Research: sources/cmake/Utilities/cmcurl/lib/curl_get_line.h
## Purpose
Declares the shared line-reading helper used by curl's state-file parsers. It documents that returned lines are complete and newline-terminated.

## Important APIs/Data Structures
The only API is `Curl_get_line(struct dynbuf *buf, FILE *input, bool *eof)`. The important data structure is `struct dynbuf`, which is owned by the caller and filled by the implementation.

## Control Flow
No implementation logic appears here. The comment is part of the contract: callers can assume a full line ending with `\n`.

## Dependencies
The header includes `curlx/dynbuf.h`, so any user of this API must already accept curl's dynamic-buffer abstraction. It also relies on `FILE` and `bool` definitions provided through broader include context.

## Integration Points
This header is a small but useful bridge between generic file readers and higher-level parsers like cookies or netrc. It keeps those modules from having to know about `fgets()` chunking details.

## Risks
The contract is slightly stronger than plain line reads, so callers that need raw file fidelity should not use it. Because the caller owns buffer sizing, misuse can still trigger oversized-line failures.

## Test/Build Signals
There are no local feature guards. Tests should verify the documented newline guarantee because that is the main semantic promise of the API.
