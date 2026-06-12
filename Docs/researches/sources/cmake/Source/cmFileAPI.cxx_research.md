# Research: sources/cmake/Source/cmFileAPI.cxx

## Purpose
`cmFileAPI.cxx` implements CMake’s file-based API coordinator. It discovers query files under `.cmake/api/v1/query` and the user config equivalent, parses top-level and client-scoped requests, validates supported object kinds and versions, builds reply indexes and per-object JSON payloads, writes reply files with stable or time-based suffixes, and removes stale replies after successful generation. It is the dispatch layer that connects generic file-API protocol handling to object-specific dumpers such as codemodel, cache, cmake-files, configure-log, and toolchains.

## Important APIs/data structures
- Public entry points:
  `ReadQueries()`, `GetConfigureLogVersions()`, `WriteReplies(IndexFor)`, `MaybeJsonFile`, `ReportCapabilities()`, `AddProjectQuery`, and `BuildVersion`.
- `enum class IndexFor`: distinguishes successful generation from failed configure/compute/generate states, which alters reply contents.
- Internal protocol data structures:
  `Object`, `Query`, `ClientRequest`, `ClientRequests`, `ClientQueryJson`, `ClientQuery`, and `RequestVersion`.
- Filesystem/JSON helpers:
  `LoadDir`, `RemoveOldReplyFiles`, `ReadJsonFile`, `WriteJsonFile`, `ComputeSuffixHash`, `ComputeSuffixTime`.
- Query parsing/build helpers:
  `ReadQuery`, `ReadClient`, `ReadClientQuery`, `BuildReplyIndex`, `BuildReply`, `BuildReplyEntry`, `AddReplyIndexObject`, `BuildObject`.
- Request-version handlers:
  `ReadRequestVersions`, `ReadRequestVersion`, `NoSupportedVersion`.
- Object-kind dispatchers:
  `BuildClientRequestCodeModel`, `BuildCodeModel`, `BuildClientRequestConfigureLog`, `BuildConfigureLog`, `BuildClientRequestCache`, `BuildCache`, `BuildClientRequestCMakeFiles`, `BuildCMakeFiles`, `BuildClientRequestToolchains`, `BuildToolchains`, `BuildClientRequestInternalTest`, `BuildInternalTest`.

## Control flow
1. The constructor computes output-directory and optional user-config-directory API roots, then creates strict JSON reader/writer instances.
2. `ReadQueries()` checks whether query directories exist, loads directory entries from project and optional user locations, and partitions them into top-level object queries versus `client-*` subdirectories.
3. `ReadClient()` loads one client directory; `ReadClientQuery()` parses `query.json`, preserving raw `client`/`requests` values and validating requests into `ClientRequests`.
4. `WriteReplies(IndexFor)` records the build outcome, writes a reply index if any query exists, and removes stale reply files only on success.
5. `BuildReplyIndex()` assembles:
   CMake metadata, top-level replies, per-client replies, and the array of generated reply objects.
6. `BuildReply`/`BuildClientReply` convert known queries into reply entries and unknown ones into error objects.
7. `BuildReplyEntry()` either returns a generation error for object kinds that require a generated buildsystem or delegates to `AddReplyIndexObject()`.
8. `AddReplyIndexObject()` memoizes object generation, invokes `BuildObject()` once per `(kind, version)`, writes the object JSON file, and stores its index entry.
9. Kind-specific request builders select the highest supported protocol version compatible with the request, while `Build*` object methods call object-specific dumpers and annotate returned JSON with `kind` and version metadata.
10. `ReportCapabilities()` publishes supported object kinds/versions for `cmake -E capabilities`, and `AddProjectQuery()` lets project code inject top-level queries for a subset of kinds.

## Dependencies
- JSON stack: `Json::Value`, `Json::CharReader`, `Json::StreamWriter`.
- Filesystem and directory traversal: `cmsys::Directory`, `cmsys::ofstream`, `cmSystemTools`.
- Hashing/timestamp helpers: `cmCryptoHash`, `cmTimestamp`, standard chrono/time facilities.
- Object-specific dumpers: `cmFileAPICodemodel.h`, `cmFileAPIConfigureLog.h`, `cmFileAPICache.h`, `cmFileAPICMakeFiles.h`, `cmFileAPIToolchains.h`.
- Core CMake state: `cmake`, `cmGlobalGenerator`, version-reporting and generator JSON emission.
- String utilities: `cmStringAlgorithms`, `cmext::string_view`, `cm::optional`.

## Integration points
- Invoked by higher-level CMake configure/generate flows to read queries before work and write replies after work.
- Calls out to object-dumper modules for actual payload generation while owning the protocol envelope and file lifecycle.
- Consumes both project-local `.cmake/api/v1` state and user-shared CMake config API queries.
- Supports project-side query injection through `AddProjectQuery`, but intentionally refuses project requests for `ConfigureLog` and `InternalTest`.
- Reply filenames are part of the public file-API contract, with `index-*`/`error-*` time-stamped indexes and hash-suffixed object files.

## Risks
- The protocol parser is intentionally strict on structure but permissive on duplicate keys; behavior can still be surprising for malformed client `query.json`.
- `WriteJsonFile` uses a shared `tmp.json` path under `APIv1`; concurrent writers or re-entrancy would be risky if the surrounding system ever became parallel.
- Version support constants are manually synchronized with documentation and tests; drifting those values without updating related files would break compatibility checks.
- Unsupported or failed-generation replies are encoded as JSON error objects rather than hard failures, so callers must inspect content carefully.
- Stale-reply cleanup only happens on success, meaning failed runs intentionally preserve old object files; consumers must treat the latest index as authoritative.

## Test/build signals
- Comments explicitly tie `CodeModelV2Minor` to `Help/manual/cmake-file-api.7.rst` and `Tests/RunCMake/FileAPI/codemodel-v2-check.py`, and tie configure-log version changes to the manual.
- `IndexFor` behavior encodes failed configure/compute/generate states directly in reply production, signaling the buildsystem lifecycle is part of the tested public contract.
- The use of stable hash suffixes for object files and timestamp suffixes for indexes reflects expected incremental behavior for external file-API consumers.
