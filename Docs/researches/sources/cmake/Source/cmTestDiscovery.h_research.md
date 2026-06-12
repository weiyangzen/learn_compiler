# Research: sources/cmake/Source/cmTestDiscovery.h

## Purpose
Declares a reusable argument schema for test-discovery features that need to capture a discovery command, matching pattern, and test invocation/properties.

## Important APIs/Data Structures
`cmTestDiscoveryArgs` derives from `ArgumentParser::ParseResult` and declares typed fields for `COMMAND`, `DISCOVERY_ARGS`, `DISCOVERY_MATCH`, `DISCOVERY_PROPERTIES`, `TEST_NAME`, `TEST_ARGS`, and `TEST_PROPERTIES`. The templated `cmTestDiscoveryParser<Args>()` binds those keywords into a `cmArgumentParser`.

## Control Flow
The parser factory uses a `static_assert` to require the target `Args` type to derive from `cmTestDiscoveryArgs`, then binds all supported keywords in one place.

## Dependencies
Depends on `cmArgumentParser.h` and the string-literal `_s` bindings exposed there.

## Integration Points
This header is shared infrastructure for commands or generators that implement test discovery workflows, ensuring consistent keyword parsing across those call sites.

## Risks
Because the parser schema is centralized, keyword or field changes here affect all consumers at once. Required-versus-optional behavior is encoded in the field wrapper types and must stay aligned with callers' expectations.

## Test/Build Signals
Parser-focused tests should verify required fields, empty-list handling, and rejection of missing non-empty values. Compile-time static-assert coverage also matters for derived argument structs.
