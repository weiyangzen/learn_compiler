# Research: sources/cmake/Utilities/cmcurl/lib/curl_fopen.h
## Purpose
Declares curl's safe-write file-opening helper used by persistent state writers. It exposes a higher-level contract than plain `fopen()` by returning both a writable stream and a temporary filename when atomic replacement is needed.

## Important APIs/Data Structures
The header exports `Curl_fopen(struct Curl_easy *data, const char *filename, FILE **fh, char **tempname)`. It relies on `curlx/fopen.h` for the underlying portable file wrapper types and helpers.

## Control Flow
The header itself has no runtime logic. Callers invoke `Curl_fopen()`, write to the returned stream, and later rename the temp path if `tempname` is non-NULL.

## Dependencies
It includes `curlx/fopen.h`, which carries the portable file wrapper surface used throughout curl. The API also depends on `Curl_easy` for error reporting and randomness access in the implementation.

## Integration Points
Cookie jar and other state writers use this header instead of raw `fopen()` when they need crash-safe output. The explicit `tempname` out-parameter is the integration hook that enables atomic publish after successful writes.

## Risks
The caller owns the follow-up rename/cleanup sequence, so misuse can leave temp files around or skip atomic replacement. The dual return contract also means partial success must be handled carefully.

## Test/Build Signals
There are no feature guards in the header itself. Validation should focus on the calling convention: successful stream creation, temp-path propagation, and cleanup behavior when the implementation returns an error.
