# Research: sources/cmake/Source/cmFileAPI.h

## Purpose
`cmFileAPI.h` declares the central coordinator for CMake’s file API. It defines the public interface for reading queries, selecting requested object versions, writing replies, advertising capabilities, and injecting project-originated queries, while also declaring the private protocol and caching structures used to coordinate object generation across the various file-API dump modules.

## Important APIs/data structures
- Public API:
  `cmFileAPI(cmake*)`, `ReadQueries()`, `GetConfigureLogVersions()`, `WriteReplies(IndexFor)`, `GetCMakeInstance()`, `MaybeJsonFile`, `ReportCapabilities()`, `AddProjectQuery`, and `BuildVersion`.
- Public enums:
  `IndexFor` and `ObjectKind`.
- Core private structures:
  `Object`, `Query`, `ClientRequest`, `ClientRequests`, `ClientQueryJson`, `ClientQuery`, and `RequestVersion`.
- Reply-generation helpers:
  `BuildReplyIndex`, `BuildReply`, `BuildReplyEntry`, `AddReplyIndexObject`, `BuildObject`, `BuildClientReply`, `BuildClientReplyResponses`, `BuildClientReplyResponse`.
- Object-kind/version-specific builders for codemodel, configure-log, cache, cmake-files, toolchains, and internal test objects.
- State members:
  `CMakeInstance`, `APIv1`, `UserAPIv1`, `ReplyFiles`, `QueryExists`, `TopQuery`, `ClientQueries`, `ReplyIndexObjects`, `ReplyIndexFor`, `JsonReader`, `JsonWriter`.

## Control flow
1. Construction binds the class to a `cmake` instance and prepares path/JSON state.
2. External callers use `ReadQueries()` and `WriteReplies()` as the lifecycle entry points.
3. Internally, the private structures collect top-level and client-scoped query state, which is later transformed into reply index entries and standalone JSON payload files.
4. Object-kind-specific build helpers are selected through `ObjectKind` dispatch and version negotiation helpers.

## Dependencies
- Requires `cmake` forward declaration and JSON reader/value/writer APIs.
- Uses STL containers for query/reply bookkeeping and caching.
- Depends on definitions in the `.cxx` file and on external dumper modules referenced by the private method declarations.

## Integration points
- Serves as the shared context object passed into specialized dumpers like cache and cmake-files.
- Exposes `GetCMakeInstance()` so helper modules can access global CMake state without each needing to know how file-API orchestration is wired.
- Encodes the public protocol surface for both directory-based query files and client `query.json` request arrays.

## Risks
- A large amount of protocol detail is concentrated in one class, making the header a high-coupling point for file-API evolution.
- Adding new object kinds requires synchronized edits to the enum, name mapping, request selection, reply building, capabilities reporting, and any related documentation/tests.
- Internal structures are nested and tightly coupled to the implementation, which increases maintenance cost when protocol rules change.

## Test/build signals
- The header itself contains no executable checks, but its object-kind and method declarations define the protocol surface validated by the implementation’s documentation/test synchronization comments.
- The presence of `MaybeJsonFile` and `ReplyIndexObjects` highlights that reply-file indirection is intentional protocol behavior, not an incidental optimization.
