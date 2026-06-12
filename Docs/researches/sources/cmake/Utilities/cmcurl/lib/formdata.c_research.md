# Research: sources/cmake/Utilities/cmcurl/lib/formdata.c

## Purpose
Implements curl’s legacy `curl_formadd` / `curl_formget` / `curl_formfree` API and bridges that older `curl_httppost` representation into the newer MIME engine. It is a compatibility layer that still performs parsing, validation, ownership decisions, and multipart serialization.

## Important APIs/Data Structures
- Internal `struct FormInfo`: temporary parse-time accumulator defined in `formdata.h`.
- `curl_formadd(...)`: public variadic API that builds a linked `curl_httppost` chain.
- `curl_formget(...)`: serializes a `curl_httppost` chain via a callback by first converting to MIME parts.
- `curl_formfree(...)`: deep-frees a `curl_httppost` chain.
- `Curl_getformdata(CURL *data, curl_mimepart *finalform, struct curl_httppost *post, curl_read_callback fread_func)`: internal bridge from legacy form posts to MIME trees.
- Key helpers:
  - `AddHttpPost`
  - `NewFormInfo`
  - `FormInfoCopyField`
  - `AddFormInfo`
  - `FormAddCheck`
  - `free_chain`
  - `setname`

## Control Flow
- `curl_formadd()` forwards to `FormAdd()` with a `va_list`.
- `FormAdd()`:
  - allocates a `FormInfo` accumulator list,
  - parses `CURLFORM_*` options from variadic arguments or `CURLFORM_ARRAY`,
  - records pointers vs copied data using flag bits,
  - creates additional `FormInfo` nodes for repeated file/content-type cases,
  - validates completeness and option combinations through `FormAddCheck()`,
  - converts temporary `FormInfo` nodes into heap-owned `curl_httppost` nodes with `AddHttpPost()`,
  - frees temporary accumulators and either links the new chain into the caller’s list or tears it back down on error.
- `FormAddCheck()` is the key semantic validator:
  - rejects incomplete or contradictory combinations,
  - synthesizes missing content types from filenames,
  - copies fields that were requested as copy semantics,
  - enforces null-byte and overflow checks,
  - materializes final `curl_httppost` nodes.
- `curl_formget()`:
  - converts the form chain to a top-level MIME part via `Curl_getformdata()`,
  - prepares multipart headers,
  - repeatedly reads bytes with `Curl_mime_read()` and forwards them to the caller callback.
- `Curl_getformdata()`:
  - initializes a `curl_mime` tree under `finalform`,
  - iterates top-level `curl_httppost` items,
  - creates nested multipart groups when `post->more` exists,
  - maps legacy field names, headers, content types, filenames, buffers, callbacks, or file-based content into MIME parts,
  - supports stdin pseudo-file `"-"` through `curl_mime_data_cb`,
  - cleans the partially built result on failure.
- If HTTP or form API support is disabled, stub implementations return `CURL_FORMADD_DISABLED` or no-op.

## Dependencies
- `mime.h` is the core downstream dependency; most serialization now targets MIME parts.
- `urldata.h` for `struct Curl_easy`.
- `bufref.h` and `curlx/strdup.h` for deferred copy/ownership handling.
- `curlx/fopen.h` and standard `stdin` handling for pseudo-file uploads.
- Build gates: `!CURL_DISABLE_HTTP && !CURL_DISABLE_FORM_API`.

## Integration Points
- User-facing legacy form APIs still enter here even though modern code prefers MIME.
- HTTP multipart upload code consumes the MIME tree produced by `Curl_getformdata()`.
- Content-type deduction flows through `Curl_mime_contenttype`.
- Callback-backed uploads integrate with user-provided `curl_read_callback`.

## Risks
- Variadic parsing is brittle by nature; wrong option/value pairing from callers can create subtle invalid states that must be caught by validation.
- Ownership rules are mixed: some fields are copied, some are borrowed, and cleanup behavior depends on flag bits. Regressions here can become double-frees or leaks.
- `"-"` stdin compatibility is intentionally preserved despite known limitations around redirected or reopened stdin.
- Legacy `curl_httppost` and newer MIME behavior must remain semantically aligned, which raises maintenance risk when MIME evolves.

## Test/Build Signals
- Comments reference unit test `1308` for `curl_formadd` / `curl_formget`.
- Disabled-build stubs provide a clean compile-time signal when HTTP or form APIs are excluded.
- Practical verification signals are multipart upload tests, callback streaming cases, repeated file fields, and memory-error cleanup paths.
