# Research: sources/cmake/Utilities/cmcurl/lib/dynhds.h

## Purpose
Declares a bounded dynamic header-list abstraction for storing HTTP header name/value pairs and exporting them in HTTP/1 or nghttp2-friendly forms.

## Important APIs/data structures
- `struct dynhds_entry`: stable `name`/`value` pointers plus lengths.
- `struct dynhds`: entry array, allocation counters, aggregate size counters, and options.
- Options: `DYNHDS_OPT_NONE`, `DYNHDS_OPT_LOWERCASE`.
- APIs for lifecycle, querying, mutation, HTTP/1 parsing/printing, `Curl_dynhds_cset`, and optional `Curl_dynhds_to_nva`.

## Control flow
- No runtime logic in the header, but comments specify:
- limits are per-entry-count and total string bytes,
- `Curl_dynhds_h1_*` functions parse one header line at a time,
- `Curl_dynhds_h1_dprint()` omits the terminating blank line.

## Dependencies
- `curl_setup.h`, `curlx/dynbuf.h`, forward declaration of `struct dynbuf`.
- Optional nghttp2 integration under `USE_NGHTTP2`.
- Implementation in [`dynhds.c`](sources/cmake/Utilities/cmcurl/lib/dynhds.c).

## Integration points
- Shared contract for HTTP layers that need mutable headers independent of protocol version.

## Risks
- Header declares `Curl_dynhds_cset()` but this source subset does not define it in `dynhds.c`; that suggests implementation may be elsewhere, generated, or this subset is incomplete around that symbol.
- Callers must respect lifetime of returned entry pointers and any `nghttp2_nv` arrays derived from them.

## Test/build signals
- API shape strongly suggests unit tests around entry limits, parsing, and case handling.
- Optional nghttp2 declarations change the available surface area by build.
