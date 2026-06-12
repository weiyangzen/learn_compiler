# Research: sources/cmake/Source/CTest/cmCTestSubmitHandler.cxx

## Purpose
This file implements the concrete submission stage for CTest dashboards. It selects the files to upload, interprets server responses, performs HTTP submission through libcurl, supports CDash's file-upload protocol, honors retry settings, and records submission success, warnings, or errors.

## Important APIs/Data Structures
- `cmCTestSubmitHandler` derives from `cmCTestGenericHandler`.
- `ResponseParser` parses XML snippets returned by CDash-style responses, extracting status, message, md5, filename, and build id.
- `ProcessHandler` is the main dashboard-stage entry point.
- `SubmitUsingHTTP` uploads regular dashboard XML/files.
- `HandleCDashUploadFile` implements the two-step CDash upload API: query-by-md5/buildid then file upload.
- State includes `SubmitPart[]`, `Files`, `HttpHeaders`, proxy settings, retry values, warning/error flags, and optional CDash-upload parameters.

## Control Flow
- The constructor defaults to submitting all parts and seeds HTTP headers from command-line options.
- `ProcessHandler` branches immediately to `HandleCDashUploadFile` when the command requested the upload protocol.
- Normal submission validates `BuildDirectory`, starts a submit log, loads proxy settings from `HTTP_PROXY*` environment variables, collects explicit files and part-produced XML files, expands coverage logs, de-duplicates filenames, appends `Done.xml` last when requested, and calls `SubmitUsingHTTP`.
- `SubmitUsingHTTP` configures curl, uploads each file, parses server responses, retries failed submissions using configured delay/count, and records warnings/errors from response content.
- `HandleCDashUploadFile` computes md5, requests/obtains build metadata, skips already-uploaded files, uploads the file payload, and retries both request and upload steps when needed.

## Dependencies
- Depends on libcurl, `cmCTestCurl`, JsonCpp, `cmCryptoHash`, `cmXMLParser`, and CTest configuration values such as `SubmitInactivityTimeout`, retry settings, and current tag/build/site names.
- Uses `cmSystemTools` for globbing, delay loops, uppercase conversion, and environment access.

## Integration Points
- Consumes submit-file lists built up by other handlers through `CTest->AddSubmitFile` and `GetSubmitFiles`.
- Updates `CTest`'s build id when the server response contains one.
- Produces the final transport step behind the `ctest_submit` command.

## Risks
- Submission semantics span legacy XML response parsing and newer JSON-based CDash upload flows, which increases protocol surface.
- Proxy configuration comes from process environment variables, so ambient CI environment can change behavior without script changes.
- Error detection partly scans raw server output for the strings `WARNING` and `ERROR`, which is simple but potentially noisy.
- Retry loops are synchronous and blocking, which is acceptable for a dashboard stage but lengthens failure paths.

## Test/Build Signals
- Observable behaviors include proxy discovery, selected-file ordering, `Done.xml` last, coverage-log globbing, response parsing, retry handling, and build-id extraction.
- `GetSubmitInactivityTimeout` provides a specific validation/error path for malformed timeout configuration.
- The split between normal submit and CDash-upload mode should remain covered because they use different transport flows.
