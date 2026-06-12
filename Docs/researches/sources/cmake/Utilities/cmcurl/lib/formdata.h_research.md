# Research: sources/cmake/Utilities/cmcurl/lib/formdata.h

## Purpose
Declares the temporary parse-time data structure and internal conversion entry point used by curl’s legacy form API implementation.

## Important APIs/Data Structures
- `struct FormInfo`
  - `bufref` fields for `name`, `value`, `contenttype`, and `showfilename`
  - raw pointers for `buffer` and callback user data `userp`
  - `more` linkage for repeated file-like subparts under one field name
  - `contentheader` for per-part custom headers
  - `contentslength`, `namelength`, `bufferlength`, and `flags` encoding ownership and behavior
- `Curl_getformdata(...)`: converts a `curl_httppost` linked list into MIME parts.

## Control Flow
- The header encodes the two-stage model used in `formdata.c`:
  - accumulate incoming `CURLFORM_*` options into `FormInfo`
  - validate and transform that temporary structure into persistent `curl_httppost` and then MIME parts

## Dependencies
- `bufref.h` for deferred pointer-or-copy field storage.
- `curl_httppost`, `curl_mimepart`, and callback types from the curl core headers.
- Entire header is gated by `CURL_DISABLE_FORM_API`.

## Integration Points
- Used only by `formdata.c` in this subset, but the exported `Curl_getformdata()` is consumed by higher HTTP upload paths that need MIME objects from legacy inputs.
- `FormInfo` directly mirrors the option space of the external `curl_formadd` API.

## Risks
- `FormInfo` stores a mixture of borrowed and owned data, so downstream code must interpret `flags` consistently.
- `showfilename` semantics are distinct from actual file path semantics; confusion here can produce incorrect multipart filenames.

## Test/Build Signals
- Build signal is mostly structural: consumers must compile only when form API support is enabled.
- Runtime confidence comes from legacy multipart API coverage rather than standalone tests for this header.
